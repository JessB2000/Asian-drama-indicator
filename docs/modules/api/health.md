# health

**App:** apps/api
**Caminho:** `internal/handlers/health.go`
**Status:** estável

## Propósito
Endpoint de liveness/readiness para orquestração de containers e monitoramento.

## API pública
- `Health(database *sqlx.DB) http.HandlerFunc` — registrado em `GET /healthz`
  no `cmd/api/main.go`. Responde `200 {"status":"ok"}` se o ping no banco
  funcionar, `503 {"status":"degraded"}` caso contrário.

## Dependências
- Internas: `internal/db` (recebe o `*sqlx.DB` já aberto).
- Externas: stdlib (`encoding/json`, `net/http`).

## Configuração
Nenhuma além da já lida por `internal/config`/`internal/db`.

## Notas de segurança
Não expõe detalhes do erro de conexão na resposta (só o status), para não
vazar informação de infraestrutura para quem chama o endpoint.

## Como testar
```
cd apps/api && go test ./internal/handlers/...
```
Ainda sem teste — próximo passo: `httptest` com um `*sqlx.DB` real apontando
para um Postgres de teste, cobrindo os dois casos (ok/degraded).
