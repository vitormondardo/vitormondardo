# Arquitetura do Sistema

## 1. Visão Geral

O sistema é uma **pipeline estática orientada a eventos e agendamento (Static Asset Generation Pipeline)** hospedada no GitHub. Seu objetivo é manter o perfil GitHub (`README.md`) atualizado com métricas visuais próprias (gráfico de contribuições e card de linguagens mais utilizadas) sem depender de servidores externos de backend para renderização desses dados.

### Características Principais

- **Zero dependências de runtime de terceiros (`node_modules`):** os scripts usam exclusivamente módulos nativos do Node.js 20 (`node:fs` e `fetch` nativo).
- **Persistência no próprio repositório Git:** os artefatos SVG gerados são versionados na pasta `assets/` na branch `main` (e na branch `output` no caso do workflow *snake*).
- **Renderização adaptativa no cliente (GitHub UI):** o `README.md` utiliza `<picture>` com `prefers-color-scheme` para alternar automaticamente entre tema claro e escuro.

## 2. Diagrama de Arquitetura

```mermaid
flowchart TD
    subgraph Triggers["Gatilhos (GitHub Actions)"]
        CRON["Schedule Cron\n0 0 * * * (UTC)"]
        MANUAL["Workflow Dispatch\n(Execução Manual)"]
    end

    subgraph Workflows["Pipelines CI/CD"]
        WF1[".github/workflows/contributions.yml\n(Ubuntu + Node.js 20)"]
        WF2[".github/workflows/snake.yml\n(Platane/snk@v3)"]
    end

    subgraph Scripts["Geradores Locais (ES Modules)"]
        S1["scripts/contributions.mjs"]
        S2["scripts/languages.mjs"]
    end

    subgraph External["APIs & Serviços Externos"]
        GQL["GitHub GraphQL API\nhttps://api.github.com/graphql"]
        CAPS["capsule-render.vercel.app\n(Banner / Footer)"]
        TYPING["readme-typing-svg.demolab.com\n(Typing SVG)"]
        STREAK["streak-stats.demolab.com\n(GitHub Streak)"]
        BADGES["img.shields.io / skillicons.dev / komarev"]
    end

    subgraph Storage["Armazenamento Git"]
        ASSETS["assets/\n- contributions-dark.svg\n- contributions-light.svg\n- top-languages.svg"]
        OUT["Branch output\n- github-contribution-grid-snake*.svg"]
    end

    README["README.md\n(Perfil GitHub EN / PT-BR)"]

    CRON --> WF1
    MANUAL --> WF1
    CRON --> WF2
    MANUAL --> WF2

    WF1 --> S1
    WF1 --> S2

    S1 -->|"POST GraphQL\n(GITHUB_TOKEN)"| GQL
    S2 -->|"POST GraphQL\n(PRIVATE_REPOS_TOKEN || GITHUB_TOKEN)"| GQL

    S1 -->|writeFileSync| ASSETS
    S2 -->|writeFileSync| ASSETS
    WF2 -->|ghaction-github-pages| OUT

    ASSETS --> README
    CAPS --> README
    TYPING --> README
    STREAK --> README
    BADGES --> README
```

## 3. Componentes

| Componente | Arquivo | Responsabilidade |
| :--- | :--- | :--- |
| **Orquestrador de Métricas** | `.github/workflows/contributions.yml` | Executa diariamente os scripts de geração e realiza commit/push caso haja alterações em `assets/`. |
| **Orquestrador Snake** | `.github/workflows/snake.yml` | Gera SVGs animados *snake* a partir do histórico de contribuições e publica na branch `output`. |
| **Gerador de Contribuições** | `scripts/contributions.mjs` | Busca o `contributionCalendar` do usuário via GraphQL e gera `assets/contributions-dark.svg` e `assets/contributions-light.svg`. |
| **Gerador de Linguagens** | `scripts/languages.mjs` | Percorre paginadamente os repositórios do usuário (`ownerAffiliations: OWNER`, `isFork: false`), soma bytes por linguagem e gera `assets/top-languages.svg`. |
| **Camada de Apresentação** | `README.md` | Estrutura o perfil bilíngue (Inglês e Português), referenciando os SVGs locais e badges/widgets externos. |

## 4. Fluxo de Dados

### 4.1 Fluxo do Gráfico de Contribuições (`contributions.mjs`)

1. Lê `GH_USER` (fallback `"vitormondardo"`) e `GH_TOKEN` do ambiente.
2. Envia uma query GraphQL para `https://api.github.com/graphql` solicitando `contributionsCollection.contributionCalendar` (`totalContributions`, `weeks`, `contributionDays`).
3. Valida se `json.data` existe; caso contrário, lança erro interrompendo o job.
4. Calcula o máximo diário de contribuições (`max`) para normalizar a intensidade de cores em 5 níveis (`0` a `4`).
5. Gera duas strings SVG (`dark` e `light`) com animações CSS (`@keyframes in`) e suporte a `prefers-reduced-motion: reduce`.
6. Escreve os arquivos em `assets/contributions-dark.svg` e `assets/contributions-light.svg`.

### 4.2 Fluxo do Card de Linguagens (`languages.mjs`)

1. Lê `GH_USER` (fallback `"vitormondardo"`) e `GH_TOKEN` (`PRIVATE_REPOS_TOKEN` com fallback para `GITHUB_TOKEN`).
2. Executa um loop de paginação por cursor (`first: 100, after: $after`) na API GraphQL buscando `repositories(ownerAffiliations: OWNER, isFork: false)`.
3. Para cada repositório retornado, itera até 10 linguagens ordenadas por `SIZE DESC` e acumula o total de bytes em um `Map`.
4. Ordena as linguagens por tamanho decrescente e seleciona as **top 8**.
5. Calcula percentuais relativos ao total acumulado e monta o SVG `#1a1b27` (estilo Tokyo Night) com barra proporcional e legenda em 2 colunas.
6. Escreve o resultado em `assets/top-languages.svg`.

### 4.3 Fluxo de Persistência

No workflow `contributions.yml`:
1. Configura identidade Git para `github-actions[bot]`.
2. Adiciona o diretório `assets/` ao stage (`git add assets`).
3. Executa `git diff --cached --quiet || git commit -m "chore: update contributions graph"` para evitar commits vazios.
4. Faz `git push` para a branch padrão.
