# ADR-001: Geração local de SVGs via GitHub Actions em `assets/`

- **Status:** Aceita
- **Componentes afetados:** `.github/workflows/contributions.yml`, `scripts/contributions.mjs`, `scripts/languages.mjs`, `assets/*.svg`, `README.md`

## Contexto

Serviços públicos de geração de estatísticas para README do GitHub (como `github-readme-stats` hospedados em instâncias compartilhadas) frequentemente sofrem com *rate limit*, indisponibilidade temporária, lentidão no carregamento e limitação para contabilizar repositórios privados sem exposição de tokens a terceiros.

## Decisão

Gerar os principais cards de atividade (`contributions-dark.svg`, `contributions-light.svg` e `top-languages.svg`) dentro do próprio repositório por meio de um workflow agendado no GitHub Actions (`.github/workflows/contributions.yml`), salvando os SVGs estáticos na pasta `assets/` e referenciando-os diretamente no `README.md`.

## Alternativas Consideradas

1. **Usar exclusivamente serviços externos de stats:** menor manutenção inicial, porém sujeito a instabilidade externa, tempo de resposta variável e ausência de dados de repositórios privados com controle próprio do token.
2. **Manter um backend próprio (VPS/Serverless):** controle total, mas custo operacional e complexidade desnecessários para dados que precisam ser atualizados apenas diariamente.

## Consequências

### Positivas
- Carregamento rápido e confiável dos SVGs diretamente pelo CDN do GitHub.
- Controle total sobre layout, paleta de cores, idioma dos rótulos e animações CSS.
- Histórico de evolução dos gráficos versionado no Git.

### Negativas / Trade-offs
- Os gráficos têm latência máxima de atualização de até 24 horas entre execuções do cron (mitigável via `workflow_dispatch`).
- Gera commits automáticos diários (`chore: update contributions graph`) quando há alteração nos SVGs.
