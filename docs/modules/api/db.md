# db

**App:** apps/api
**Caminho:** `internal/db`
**Status:** estável

## Propósito
Abre e valida o pool de conexão com o Postgres.

## API pública
- `New(dsn string) (*sqlx.DB, error)` — abre a conexão via driver `pgx`
  (registrado via `stdlib`) e faz um `PingContext` com timeout de 5s antes de
  retornar. Retorna erro se abrir ou pingar falhar.

## Dependências
- Internas: nenhuma.
- Externas: `github.com/jmoiron/sqlx`, `github.com/jackc/pgx/v5/stdlib`.

## Configuração
Recebe o DSN de fora (de `internal/config`) — não lê variável de ambiente
diretamente.

## Notas de segurança
O timeout de 5s no ping evita travar o boot da aplicação se o banco estiver
indisponível. Todo código que usa o `*sqlx.DB` retornado deve parametrizar
queries (nunca `fmt.Sprintf`/concatenação para montar SQL).

## Como testar
```
cd apps/api && go test ./internal/db/...
```
Ainda sem teste — precisa de um Postgres de teste (ex: testcontainers) para
testar de verdade a conexão.
