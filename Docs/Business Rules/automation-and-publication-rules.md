# Regras de Negócio — Automação e Publicação

Baseado em [`.github/workflows/contributions.yml`](../../.github/workflows/contributions.yml) e [`.github/workflows/snake.yml`](../../.github/workflows/snake.yml).

## RN-AUT-01: Periodicidade de Atualização
- Ambos os workflows (`Generate Contributions Graph` e `Generate Snake`) executam automaticamente **1 vez ao dia às 00:00 UTC** (`cron: "0 0 * * *"`).
- Ambos suportam execução sob demanda via `workflow_dispatch`.

## RN-AUT-02: Idempotência de Commits
- O workflow `contributions.yml` só cria um commit quando há alteração real nos arquivos dentro de `assets/` (`git diff --cached --quiet || git commit -m "chore: update contributions graph"`).
- Se nenhuma métrica ou SVG mudou desde a execução anterior, nenhum commit é gerado.

## RN-AUT-03: Identidade de Autoria Automatizada
- Todos os commits automáticos de atualização de gráficos utilizam estritamente a identidade oficial do bot do GitHub Actions:
  - `user.name`: `github-actions[bot]`
  - `user.email`: `41898282+github-actions[bot]@users.noreply.github.com`

## RN-AUT-04: Segregação de Branches por Tipo de Artefato
- Os SVGs gerados pelos scripts próprios (`contributions-dark.svg`, `contributions-light.svg`, `top-languages.svg`) são versionados na branch principal (`main`) dentro de `assets/`.
- Os SVGs gerados pelo workflow `Generate Snake` (`Platane/snk@v3`) são publicados na branch dedicada `output` (`target_branch: output`), mantendo a branch `main` livre de commits do plugin *snake*.

## RN-AUT-05: Falha Rápida em Erro de API
- Caso a resposta da API GraphQL do GitHub não contenha `json.data` (ex.: token inválido, expirado ou erro de query), ambos os scripts lançam exceção (`throw new Error(JSON.stringify(json))`), interrompendo o workflow antes da etapa de commit para evitar sobrescrever `assets/` com arquivos vazios ou corrompidos.
