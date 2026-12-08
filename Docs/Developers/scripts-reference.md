# Referência Técnica dos Scripts

## 1. `scripts/contributions.mjs`

Gera os gráficos SVG animados de contribuições do último ano para os temas escuro e claro.

### Variáveis de Ambiente

| Variável | Obrigatória | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `GH_USER` | Não | `"vitormondardo"` | Login do usuário GitHub consultado. |
| `GH_TOKEN` | Sim | — | Token Bearer para autenticação na API GraphQL do GitHub. |

### Query GraphQL

```graphql
query($u:String!){
  user(login:$u){
    contributionsCollection{
      contributionCalendar{
        totalContributions
        weeks{
          contributionDays{
            contributionCount
            date
            weekday
          }
        }
      }
    }
  }
}
```

### Parâmetros de Layout e Estilo

- **Dimensões da célula:** `cell = 11`, `gap = 3`, `step = 14`, `left = 30`, `top = 24`.
- **Largura dinâmica:** `left + cal.weeks.length * step + 10`.
- **Altura:** `top + 7 * step + 28` (`150px`).
- **Paletas de cores (`themes`):**
  - `dark`: `["#161b22", "#0e4429", "#006d32", "#26a641", "#39d353"]` (texto `#8b949e`).
  - `light`: `["#ebedf0", "#9be9a8", "#40c463", "#30a14e", "#216e39"]` (texto `#57606a`).
- **Animação:** classe `.c` com `animation: in .7s cubic-bezier(.22,1,.36,1) forwards` e atraso incremental por coluna (`(i * 0.045).toFixed(3)s`).

### Saídas

- `assets/contributions-dark.svg`
- `assets/contributions-light.svg`
- Log no stdout: `OK: <totalContributions> contribuições, <weeks> semanas`.

---

## 2. `scripts/languages.mjs`

Gera o card SVG com o ranking das 8 principais linguagens por volume de bytes nos repositórios próprios do usuário.

### Variáveis de Ambiente

| Variável | Obrigatória | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| `GH_USER` | Não | `"vitormondardo"` | Login do usuário GitHub consultado. |
| `GH_TOKEN` | Sim | — | Token Bearer. Com escopo `repo`, inclui repositórios privados. |

### Query GraphQL

```graphql
query($u:String!,$after:String){
  user(login:$u){
    repositories(first:100,after:$after,ownerAffiliations:OWNER,isFork:false){
      pageInfo{hasNextPage endCursor}
      nodes{
        languages(first:10,orderBy:{field:SIZE,direction:DESC}){
          edges{
            size
            node{name color}
          }
        }
      }
    }
  }
}
```

### Parâmetros de Layout e Estilo

- **Largura fixa:** `W = 340`, `pad = 20`, `barW = 300`, `rowH = 22`.
- **Altura dinâmica:** `70 + Math.ceil(top.length / 2) * rowH + 16`.
- **Fundo e tipografia:** `#1a1b27` (`rx="8"`), título `Top Languages` em `#70a5fd`, legenda em `#c0caf5` e percentuais em `#787c99`.
- **Cor padrão de linguagem:** `#8b949e` quando `e.node.color` for nulo.
- **Animação:** classe `.b` com `animation: in .8s ease forwards` (fade-in) e suporte a `prefers-reduced-motion: reduce`.

### Saídas

- `assets/top-languages.svg`
- Log no stdout: `OK: <repos> repos, <Lang1> <pct>%, ...`.
