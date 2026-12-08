# Infraestrutura e CI/CD

## 1. Ambiente de Execução

O sistema não possui servidores dedicados (VMs, containers em nuvem ou bancos de dados próprios). Toda a execução ocorre em **runners efêmeros do GitHub Actions** (`ubuntu-latest`) e a entrega do conteúdo estático é feita diretamente pelo **GitHub** (renderização do `README.md` e serving de SVGs do repositório).

| Recurso | Especificação | Onde é definido |
| :--- | :--- | :--- |
| **Runner CI/CD** | `ubuntu-latest` (GitHub-hosted) | `.github/workflows/contributions.yml`, `.github/workflows/snake.yml` |
| **Runtime** | Node.js `20` (`actions/setup-node@v4`) | `.github/workflows/contributions.yml` |
| **Checkout** | `actions/checkout@v4` (`contributions.yml`) / `actions/checkout@v3` (`snake.yml`) | `.github/workflows/*.yml` |
| **Action de Terceiros (Snake)** | `Platane/snk@v3` e `crazy-max/ghaction-github-pages@v3.1.0` | `.github/workflows/snake.yml` |

## 2. Workflows do GitHub Actions

### 2.1 `Generate Contributions Graph` (`.github/workflows/contributions.yml`)

- **Gatilhos:**
  - `schedule`: `cron: "0 0 * * *"` (diariamente à 00:00 UTC / 21:00 BRT).
  - `workflow_dispatch`: disparo manual pela interface do GitHub.
- **Permissões:**
  - `contents: write` (necessário para `git push` de volta ao repositório).
- **Etapas do Job `build`:**
  1. Checkout do repositório (`actions/checkout@v4`).
  2. Setup do Node.js 20 (`actions/setup-node@v4`).
  3. Execução de `node scripts/contributions.mjs`.
  4. Execução de `node scripts/languages.mjs`.
  5. Commit condicional em `assets/` com `github-actions[bot]` e `git push`.

### 2.2 `Generate Snake` (`.github/workflows/snake.yml`)

- **Gatilhos:**
  - `schedule`: `cron: "0 0 * * *"` (a cada 24 horas).
  - `workflow_dispatch`: disparo manual.
- **Etapas do Job `build`:**
  1. Checkout do repositório (`actions/checkout@v3`).
  2. Execução de `Platane/snk@v3` gerando:
     - `dist/github-contribution-grid-snake.svg`
     - `dist/github-contribution-grid-snake-dark.svg?palette=github-dark`
  3. Publicação do diretório `dist` na branch `output` via `crazy-max/ghaction-github-pages@v3.1.0`.

## 3. Segredos e Variáveis de Ambiente

| Nome | Tipo | Origem | Uso |
| :--- | :--- | :--- | :--- |
| `GITHUB_TOKEN` | Automático do Actions | Fornecido pelo GitHub | Autenticação na API GraphQL (dados públicos) e push para `main`/`output`. |
| `PRIVATE_REPOS_TOKEN` | Repository Secret (opcional) | Settings > Secrets > Actions | PAT com escopo `repo` usado em `scripts/languages.mjs` para incluir repositórios privados na contagem de linguagens. |
| `GH_USER` | Variável de ambiente | `${{ github.repository_owner }}` | Define o usuário alvo nas queries GraphQL (fallback local: `"vitormondardo"`). |
| `GH_TOKEN` | Variável de ambiente | Mapeado dos secrets acima | Token Bearer enviado no header `Authorization: bearer ${token}`. |

## 4. Dependências Externas em Tempo de Visualização (`README.md`)

Quando um visitante abre o perfil no GitHub, além dos SVGs locais em `assets/`, o `README.md` carrega imagens de serviços externos:

| Serviço | Finalidade no `README.md` |
| :--- | :--- |
| `capsule-render.vercel.app` | Banner superior (`type=rounded`) e rodapé (`type=waving`). |
| `readme-typing-svg.demolab.com` | Animação de texto digitado (*Typing SVG*). |
| `streak-stats.demolab.com` | Card de sequência de contribuições (*GitHub Streak*). |
| `img.shields.io` | Badges estáticos de formação, função e links de contato. |
| `komarev.com` | Contador de visualizações do perfil (`ghpvc`). |
| `skillicons.dev` | Grade de ícones de tecnologias. |

## 5. Execução Local (Desenvolvimento)

Para testar os scripts localmente antes de enviar alterações:

```bash
# Linux/macOS
export GH_USER="vitormondardo"
export GH_TOKEN="seu_token_github"
node scripts/contributions.mjs
node scripts/languages.mjs
```

```powershell
# Windows PowerShell
$env:GH_USER = "vitormondardo"
$env:GH_TOKEN = "seu_token_github"
node scripts/contributions.mjs
node scripts/languages.mjs
```
