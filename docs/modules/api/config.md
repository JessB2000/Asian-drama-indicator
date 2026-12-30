# config

**App:** apps/api
**Caminho:** `internal/config`
**Status:** estável

## Propósito
Carrega e valida a configuração da API a partir de variáveis de ambiente.

## API pública
- `Load() (*Config, error)` — lê `API_PORT` (default `8080`) e `DATABASE_URL`
  (obrigatório); retorna erro se `DATABASE_URL` estiver vazio.
- `type Config struct { Port string; DatabaseURL string }`

## Dependências
- Internas: nenhuma.
- Externas: apenas stdlib (`os`, `fmt`).

## Configuração
| Variável | Obrigatória | Default |
|---|---|---|
| `DATABASE_URL` | sim | — |
| `API_PORT` | não | `8080` |

## Notas de segurança
Nunca loga o valor de `DATABASE_URL` (contém credenciais) em nenhum ponto.

## Como testar
```
cd apps/api && go test ./internal/config/...
```
Ainda sem teste unitário — próximo passo: cobrir `Load()` com `t.Setenv` para
os casos "variável ausente" e "default aplicado".
