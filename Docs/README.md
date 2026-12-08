# Documentação do Sistema — `vitormondardo`

Documentação técnica e de negócio do repositório de perfil GitHub (`vitormondardo/vitormondardo`), responsável por apresentar o perfil profissional bilíngue (EN/PT-BR) e gerar automaticamente os gráficos SVG dinâmicos de atividade e linguagens.

## Estrutura da Documentação

| Pasta | Propósito | Conteúdo |
| :--- | :--- | :--- |
| **[Developers](./Developers/architecture.md)** | Visão técnica para desenvolvedores | Arquitetura, infraestrutura, casos de uso e referência dos scripts |
| **[ADRs](./ADRs/README.md)** | Architecture Decision Records | Decisões arquiteturais tomadas no projeto e suas justificativas |
| **[Business Rules](./Business%20Rules/README.md)** | Regras de negócio | Critérios de cálculo, filtragem, renderização e publicação |
| **[RFC](./RFC/README.md)** | Requests for Comments | Propostas de evolução e melhorias técnicas para o sistema |

## Visão Rápida do Repositório

- [`README.md`](../README.md): Página principal do perfil no GitHub (inglês e português).
- [`scripts/contributions.mjs`](../scripts/contributions.mjs): Script Node.js que consulta a API GraphQL do GitHub e gera os SVGs de contribuições (`dark` e `light`).
- [`scripts/languages.mjs`](../scripts/languages.mjs): Script Node.js que agrega linguagens dos repositórios do usuário (incluindo privados quando configurado) e gera o card SVG.
- [`.github/workflows/contributions.yml`](../.github/workflows/contributions.yml): Workflow diário do GitHub Actions que executa os scripts e faz commit dos SVGs em `assets/`.
- [`.github/workflows/snake.yml`](../.github/workflows/snake.yml): Workflow diário do GitHub Actions que gera SVGs da animação *snake* na branch `output`.
- `assets/`: Diretório com os artefatos SVG gerados (`contributions-dark.svg`, `contributions-light.svg`, `top-languages.svg`).
