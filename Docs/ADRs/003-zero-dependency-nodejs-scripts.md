# ADR-003: Scripts Node.js sem dependências externas

- **Status:** Aceita
- **Componentes afetados:** `scripts/contributions.mjs`, `scripts/languages.mjs`, `.github/workflows/contributions.yml`

## Contexto

Os scripts do repositório precisam apenas realizar requisições `POST` JSON para a API GraphQL do GitHub, processar objetos em memória e gravar arquivos SVG no disco.

## Decisão

Implementar os scripts como ES Modules (`.mjs`) utilizando exclusivamente APIs nativas do Node.js 20 (`fetch` global e `node:fs`), mantendo o repositório sem `package.json`, `package-lock.json` ou `node_modules`.

## Alternativas Consideradas

1. **Usar `@octokit/graphql` e bibliotecas de template SVG:** adicionaria `package.json`, etapa de `npm ci` no CI e necessidade de atualização de dependências (Dependabot/vulnerabilidades).
2. **Scripts em Python ou Bash/jq:** exigiria setup específico de dependências HTTP ou parsing complexo de JSON em shell.

## Consequências

### Positivas
- Pipeline de CI extremamente rápido (sem `npm install` ou cache de pacotes).
- Zero superfície de vulnerabilidades de dependências de terceiros em runtime.
- Alinhado com a stack principal do proprietário (Node.js/TypeScript/JavaScript).

### Negativas / Trade-offs
- Templates SVG são construídos por interpolação de strings, exigindo cuidado manual caso textos dinâmicos com caracteres especiais XML sejam adicionados no futuro.
- Requer Node.js >= 18 (fixado em `node-version: 20` no workflow) para suporte nativo a `fetch`.
