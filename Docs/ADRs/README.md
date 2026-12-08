# Architecture Decision Records (ADRs)

Este diretório registra as decisões arquiteturais relevantes do sistema de perfil GitHub (`vitormondardo/vitormondardo`), documentando o contexto, a decisão tomada e as consequências observadas.

## Índice de ADRs

| ID | Título | Status |
| :--- | :--- | :--- |
| [ADR-001](./001-local-svg-generation-via-github-actions.md) | Geração local de SVGs via GitHub Actions em `assets/` | Aceita |
| [ADR-002](./002-github-graphql-api-with-private-repos-token.md) | Uso da API GraphQL do GitHub com fallback opcional de token privado | Aceita |
| [ADR-003](./003-zero-dependency-nodejs-scripts.md) | Scripts Node.js sem dependências externas (`package.json` ausente) | Aceita |
| [ADR-004](./004-dual-theme-contributions-svg-and-bilingual-readme.md) | SVGs duplos por tema (`dark`/`light`) e `README.md` bilíngue EN/PT-BR | Aceita |

## Convenção de Status

- **Proposta:** Em discussão.
- **Aceita:** Implementada e vigente no repositório.
- **Substituída:** Trocada por uma ADR posterior.
- **Obsoleta:** Não se aplica mais ao estado atual do sistema.
