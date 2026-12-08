# Regras de Negócio — Card de Linguagens (`Top Languages`)

Baseado na implementação de [`scripts/languages.mjs`](../../scripts/languages.mjs).

## RN-LNG-01: Elegibilidade de Repositórios
- Apenas repositórios onde o usuário é **proprietário direto** são contabilizados (`ownerAffiliations: OWNER`). Repositórios de organizações ou onde é apenas colaborador não entram no cálculo.
- **Forks são excluídos** (`isFork: false`) para refletir exclusivamente código autoral.
- Todos os repositórios elegíveis são percorridos via paginação por cursor (`first: 100`).

## RN-LNG-02: Visibilidade de Repositórios Privados
- Repositórios privados só são incluídos quando `GH_TOKEN` possui escopo `repo` (fornecido via secret `PRIVATE_REPOS_TOKEN` no workflow).
- Caso `PRIVATE_REPOS_TOKEN` não esteja definido, o workflow utiliza `GITHUB_TOKEN`, contabilizando apenas repositórios públicos sem falhar.

## RN-LNG-03: Agregação por Volume de Bytes
- De cada repositório elegível, são consideradas as até **10 principais linguagens** ordenadas por tamanho decrescente (`first: 10, orderBy: { field: SIZE, direction: DESC }`).
- Os tamanhos (`size`, em bytes) de cada linguagem são somados globalmente entre todos os repositórios.
- Se a API não retornar cor para uma linguagem, aplica-se a cor fallback `#8b949e`.

## RN-LNG-04: Ranking e Percentuais
- As linguagens são ordenadas pelo total de bytes em ordem decrescente e limitadas às **8 primeiras** (`slice(0, 8)`).
- O percentual de cada linguagem é calculado sobre a soma total de bytes de todas as linguagens agregadas (não apenas a soma das top 8), formatado com 1 casa decimal (`toFixed(1)`).
- Caso o total de bytes seja `0`, utiliza-se divisor `1` para evitar divisão por zero.

## RN-LNG-05: Regras Visuais do Card
- Largura fixa de `340px`, fundo `#1a1b27` com bordas arredondadas (`rx="8"`), título `Top Languages` em `#70a5fd`.
- Barra horizontal segmentada com largura mínima de `1px` por segmento visível (`Math.max(w, 1)`), garantindo visibilidade mesmo para linguagens com percentual reduzido dentro do top 8.
- Legenda distribuída em grade de **2 colunas**.
- Respeita `prefers-reduced-motion: reduce` desativando a animação de fade-in (`.b`).
