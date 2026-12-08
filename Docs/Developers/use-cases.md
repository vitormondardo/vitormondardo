# Casos de Uso

Este documento descreve os principais cenários operacionais do sistema, envolvendo o proprietário do perfil, o GitHub Actions e visitantes do perfil.

## Atores

- **Proprietário do Perfil (`vitormondardo`):** mantém o `README.md`, configura secrets e pode disparar workflows manualmente.
- **GitHub Actions (`github-actions[bot]`):** executa rotinas agendadas e atualiza artefatos SVG no repositório.
- **Visitante do GitHub:** visualiza o perfil público no GitHub (em tema claro ou escuro, inglês ou português).

---

## UC-01: Atualização Diária Automática de Métricas

- **Ator Principal:** GitHub Actions (agendado via `cron: "0 0 * * *"`).
- **Pré-condições:** Workflow `.github/workflows/contributions.yml` habilitado no repositório com permissão `contents: write`.
- **Fluxo Principal:**
  1. Às 00:00 UTC, o GitHub Actions inicia o job `build` em `ubuntu-latest`.
  2. O sistema faz checkout do código e configura o Node.js 20.
  3. O script `scripts/contributions.mjs` consulta a API GraphQL e gera `assets/contributions-dark.svg` e `assets/contributions-light.svg`.
  4. O script `scripts/languages.mjs` consulta os repositórios via API GraphQL (usando `PRIVATE_REPOS_TOKEN` se configurado, ou `GITHUB_TOKEN`) e gera `assets/top-languages.svg`.
  5. O workflow verifica se houve mudanças em `assets/`.
  6. Havendo alterações, realiza commit com a mensagem `chore: update contributions graph` e envia para o repositório.
- **Fluxo Alternativo (Sem Alterações):**
  - `git diff --cached --quiet` retorna sucesso (código 0) e nenhum commit vazio é criado.

## UC-02: Disparo Manual de Atualização

- **Ator Principal:** Proprietário do Perfil.
- **Pré-condições:** Acesso de escrita ao repositório no GitHub.
- **Fluxo Principal:**
  1. O proprietário acessa a aba **Actions** no GitHub.
  2. Seleciona o workflow `Generate Contributions Graph` (ou `Generate Snake`).
  3. Aciona **Run workflow** (`workflow_dispatch`).
  4. O pipeline executa os mesmos passos do **UC-01** imediatamente, sem aguardar o cron diário.

## UC-03: Inclusão de Repositórios Privados no Card de Linguagens

- **Ator Principal:** Proprietário do Perfil.
- **Pré-condições:** Existência de repositórios privados próprios (`ownerAffiliations: OWNER`).
- **Fluxo Principal:**
  1. O proprietário cria um Personal Access Token (PAT) com escopo `repo`.
  2. Cadastra o secret `PRIVATE_REPOS_TOKEN` em *Settings > Secrets and variables > Actions*.
  3. Na próxima execução do workflow `contributions.yml`, a expressão `${{ secrets.PRIVATE_REPOS_TOKEN || secrets.GITHUB_TOKEN }}` injeta o PAT em `GH_TOKEN`.
  4. O script `scripts/languages.mjs` passa a contabilizar bytes de linguagens tanto de repositórios públicos quanto privados.
- **Fluxo Alternativo (Secret Ausente):**
  - O workflow faz fallback automático para `secrets.GITHUB_TOKEN`, contabilizando apenas repositórios públicos.

## UC-04: Visualização Adaptativa por Tema e Idioma no GitHub

- **Ator Principal:** Visitante do GitHub.
- **Pré-condições:** Repositório público acessível em `github.com/vitormondardo`.
- **Fluxo Principal:**
  1. O visitante acessa a página do perfil.
  2. O navegador/GitHub avalia `prefers-color-scheme` na tag `<picture>` do `README.md` e carrega `assets/contributions-dark.svg` (tema escuro) ou `assets/contributions-light.svg` (tema claro).
  3. O visitante lê a versão padrão em Inglês (`#english`) ou clica em `🇧🇷 Ler em Português ↓` (`#portugues`) para navegar à seção em Português.
  4. Caso o usuário tenha `prefers-reduced-motion: reduce` ativo no sistema operacional, os SVGs exibem os elementos imediatamente sem animação de entrada.

## UC-05: Execução Local para Testes e Customização

- **Ator Principal:** Desenvolvedor / Proprietário.
- **Pré-condições:** Node.js 20+ instalado localmente e um token GitHub válido.
- **Fluxo Principal:**
  1. O desenvolvedor define as variáveis `GH_USER` e `GH_TOKEN` no shell.
  2. Executa `node scripts/contributions.mjs` e/ou `node scripts/languages.mjs`.
  3. Os arquivos em `assets/` são atualizados localmente para inspeção visual antes de qualquer alteração nos scripts ser commitada.
