# ADR-002: Uso da API GraphQL do GitHub com fallback opcional de token privado

- **Status:** Aceita
- **Componentes afetados:** `scripts/contributions.mjs`, `scripts/languages.mjs`, `.github/workflows/contributions.yml`

## Contexto

Para montar o calendário anual de contribuições (`contributionCalendar`) e a distribuição de linguagens por bytes em todos os repositórios próprios, a API REST v3 do GitHub exigiria múltiplas chamadas sequenciais por repositório. Além disso, o `GITHUB_TOKEN` padrão do GitHub Actions possui escopo restrito ao repositório atual e dados públicos.

## Decisão

1. Consumir a **GitHub GraphQL API v4** (`https://api.github.com/graphql`) em ambos os scripts para obter exatamente os campos necessários com paginação por cursor (`endCursor`).
2. Em `scripts/languages.mjs`, configurar o workflow com a expressão `${{ secrets.PRIVATE_REPOS_TOKEN || secrets.GITHUB_TOKEN }}`, permitindo que um Personal Access Token (PAT) com escopo `repo` inclua repositórios privados, sem quebrar a execução caso o secret não esteja cadastrado.

## Alternativas Consideradas

1. **API REST v3 (`/users/:user/repos` + `/repos/:owner/:repo/languages`):** exigiria 1 requisição por repositório (`N+1` chamadas), aumentando risco de *rate limit* e tempo de execução.
2. **Exigir `PRIVATE_REPOS_TOKEN` obrigatoriamente:** causaria falha no pipeline em forks ou ambientes sem o secret configurado.

## Consequências

### Positivas
- Redução drástica no número de chamadas HTTP (1 chamada para contribuições; `ceil(N / 100)` chamadas para linguagens).
- Degradação graciosa: funciona com `GITHUB_TOKEN` padrão (apenas públicos) e amplia o escopo automaticamente quando `PRIVATE_REPOS_TOKEN` está presente.

### Negativas / Trade-offs
- Requer manutenção manual do secret `PRIVATE_REPOS_TOKEN` caso o PAT expire.
