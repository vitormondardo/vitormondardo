# RFC-002: Alinhamento ou Desativação do Workflow `snake.yml`

- **Status:** Proposta
- **Escopo:** `.github/workflows/snake.yml`, `README.md`

## 1. Motivação

Atualmente o repositório mantém ativo o workflow [`.github/workflows/snake.yml`](../../.github/workflows/snake.yml), que executa diariamente (`cron: "0 0 * * *"`) usando `Platane/snk@v3` e publica os arquivos `github-contribution-grid-snake.svg` e `github-contribution-grid-snake-dark.svg` na branch `output`.

No entanto, o [`README.md`](../../README.md) atual não referencia nenhum dos SVGs da branch `output`, exibindo apenas os gráficos próprios gerados em `assets/`. Isso significa que o workflow consome minutos de GitHub Actions diariamente sem impacto visível no perfil.

## 2. Opções Propostas

### Opção A — Reintegrar ao `README.md`
Adicionar um bloco `<picture>` no `README.md` apontando para os SVGs da branch `output` (caso a animação *snake* volte a fazer parte do layout visual do perfil).

### Opção B — Remover ou Desabilitar o Agendamento
Remover o gatilho `schedule` de `.github/workflows/snake.yml` (mantendo apenas `workflow_dispatch`) ou remover o workflow caso o projeto adote definitivamente apenas os SVGs próprios (`scripts/contributions.mjs`).

### Opção C — Atualizar Actions Legadas (se mantido ativo)
Caso a Opção A seja escolhida, atualizar `actions/checkout@v3` para `actions/checkout@v4` em `snake.yml` para manter paridade com `contributions.yml` e evitar depreciações de runtime Node antigo nas actions.

## 3. Decisão Pendente

Aguarda definição do proprietário do repositório sobre manter ou descontinuar o visual *snake* no perfil.
