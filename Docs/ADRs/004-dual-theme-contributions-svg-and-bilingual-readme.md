# ADR-004: SVGs duplos por tema (`dark`/`light`) e `README.md` bilíngue EN/PT-BR

- **Status:** Aceita
- **Componentes afetados:** `scripts/contributions.mjs`, `assets/contributions-dark.svg`, `assets/contributions-light.svg`, `README.md`

## Contexto

Visitantes do GitHub utilizam tanto o tema claro quanto o tema escuro na interface web, e o perfil atende tanto recrutadores/comunidade internacional quanto o mercado brasileiro.

## Decisão

1. Gerar duas variantes independentes do gráfico de contribuições (`assets/contributions-dark.svg` e `assets/contributions-light.svg`) e renderizá-las no `README.md` por meio da tag HTML `<picture>` com `<source media="(prefers-color-scheme: ...)">`.
2. Estruturar o `README.md` em formato bilíngue de página única com âncoras internas (`#english` no topo e `#portugues` abaixo), permitindo navegação direta entre os dois idiomas.

## Alternativas Consideradas

1. **Apenas um SVG com CSS `@media (prefers-color-scheme)` interno:** nem todos os contextos de renderização de `<img>` no GitHub propagam consistentemente `prefers-color-scheme` dentro de SVGs externos; arquivos separados com `<picture>` garantem compatibilidade nativa no GitHub Markdown.
2. **Dois arquivos separados (`README.md` e `README.pt-br.md`):** manteria o arquivo menor, porém exigiria sincronização manual entre dois arquivos e desviaria a atenção do visitante para fora da página principal do perfil.

## Consequências

### Positivas
- Experiência visual consistente no gráfico de contribuições em ambos os temas do GitHub.
- Acesso imediato ao conteúdo em inglês (padrão internacional) e português no mesmo documento.

### Negativas / Trade-offs
- Alterações no texto do perfil precisam ser replicadas nas duas seções (`#english` e `#portugues`) do `README.md`.
- O card `assets/top-languages.svg` usa tema escuro fixo (`#1a1b27`, estilo Tokyo Night), não possuindo variante `light` até o momento.
