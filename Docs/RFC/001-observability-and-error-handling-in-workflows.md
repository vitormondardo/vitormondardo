# RFC-001: Observabilidade, Tratamento de HTTP/Rate Limit e Tema Claro em `top-languages.svg`

- **Status:** Proposta
- **Escopo:** `scripts/contributions.mjs`, `scripts/languages.mjs`, `README.md`

## 1. Motivação

Durante a análise do código atual dos scripts geradores, foram identificados três pontos de melhoria operacional e visual:

1. **Verificação de status HTTP e token ausente:** `scripts/contributions.mjs` e `scripts/languages.mjs` chamam `fetch(...)` e fazem `await res.json()` diretamente sem validar `res.ok` nem verificar previamente se `GH_TOKEN` está definido. Em respostas não-JSON (ex.: 502/503 do gateway), `res.json()` lança erro genérico de *SyntaxError* sem contexto de status HTTP.
2. **Escape XML em nomes dinâmicos:** Em `scripts/languages.mjs`, o nome da linguagem (`name`) é interpolado diretamente no SVG (`<text>...${name}...</text>`). Linguagens com caracteres especiais (ex.: `C++`, ou nomes com `&`) não causam problema hoje para `C++`, mas caracteres como `&` ou `<` quebrariam a validade do XML do SVG.
3. **Paridade de temas no card `top-languages.svg`:** O gráfico de contribuições possui variantes `dark` e `light` via `<picture>`, enquanto `assets/top-languages.svg` possui fundo escuro fixo (`#1a1b27`).

## 2. Proposta

1. Criar um helper compartilhado (ou padrão equivalente nos scripts) para:
   - Validar presença de `GH_TOKEN` antes de executar chamadas de rede, exibindo mensagem clara.
   - Checar `res.ok` antes de parsear JSON, registrando `res.status`, `res.statusText` e headers de rate limit (`x-ratelimit-remaining`, `x-ratelimit-reset`).
   - Aplicar função simples de *XML escaping* (`&`, `<`, `>`, `"`, `'`) em textos interpolados nos SVGs.
2. Opcionalmente gerar `assets/top-languages-dark.svg` e `assets/top-languages-light.svg` seguindo o mesmo padrão `<picture>` já adotado para contribuições.

## 3. Impacto e Compatibilidade

- **Retrocompatibilidade:** Mantém a estratégia zero-dependências (ADR-003).
- **Risco:** Baixo. Alterações isoladas nos scripts e opcionalmente na tag de imagem do `README.md`.
