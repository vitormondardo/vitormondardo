# Regras de Negócio — Gráfico de Contribuições

Baseado na implementação de [`scripts/contributions.mjs`](../../scripts/contributions.mjs).

## RN-CON-01: Janela de Tempo e Fonte de Dados
- O gráfico exibe exatamente o calendário de contribuições retornado por `user.contributionsCollection.contributionCalendar` da API GraphQL do GitHub (últimos 12 meses / ~52-53 semanas).
- O usuário alvo padrão é `vitormondardo`, podendo ser sobrescrito pela variável `GH_USER`.

## RN-CON-02: Cálculo de Níveis de Intensidade (0 a 4)
- O valor máximo de referência (`max`) é o maior `contributionCount` diário dentro do calendário retornado, com piso mínimo de `1` (`Math.max(1, ...)`), evitando divisão por zero em perfis sem contribuições.
- Cada dia recebe um nível discreto entre `0` e `4`:
  - Se `contributionCount === 0` → nível `0` (célula vazia).
  - Caso contrário → `Math.min(4, Math.ceil((n / max) * 4))`.

## RN-CON-03: Paletas de Cores por Tema
- **Modo `dark`:**
  - Níveis `0..4`: `["#161b22", "#0e4429", "#006d32", "#26a641", "#39d353"]`
  - Cor de texto: `#8b949e`
- **Modo `light`:**
  - Níveis `0..4`: `["#ebedf0", "#9be9a8", "#40c463", "#30a14e", "#216e39"]`
  - Cor de texto: `#57606a`

## RN-CON-04: Idioma e Rótulos
- O cabeçalho exibe `<totalContributions> contribuições no último ano`.
- Os rótulos do eixo vertical exibem dias alternados em português: `Seg`, `Qua`, `Sex`.
- Cada célula `<rect>` possui um `<title>` nativo para tooltip com o texto `<contributionCount> contribuições em <date>`.

## RN-CON-05: Animação e Acessibilidade
- As células animam em cascata da esquerda para a direita por semana, com atraso de `i * 0.045s` e duração de `0.7s`.
- Quando o usuário possui `prefers-reduced-motion: reduce`, a animação é desabilitada (`animation: none; opacity: 1`) garantindo exibição imediata.
