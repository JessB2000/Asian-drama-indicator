# Arquitetura — Asian-drama-indicator

> Documento vivo. Toda vez que uma decisão de tooling/estrutura muda ou algo
> novo é decidido, isso é registrado no changelog abaixo e as seções
> correspondentes são atualizadas no mesmo PR — nunca depois.

## Changelog

| Data | Mudança | Motivo |
|---|---|---|
| 2026-08-30 | Documento criado com pesquisa inicial (Python/Go/TS) | Kickoff do harness |
| 2026-08-30 | Decidido: camada unificada primeiro, depois Go | Go já tinha código; unificado dá base pras outras stacks |
| 2026-08-30 | Decidido: `pnpm` (não `npm`) para o front | Mais rápido/econômico em monorepo |
| 2026-08-30 | Decidido: Turborepo só quando doer, não agora | Projeto ainda pequeno, `pnpm workspace` sozinho resolve |
| 2026-08-30 | Decidido: `apps/ai` expõe API HTTP (FastAPI) | `apps/api` (Go) consome recomendações via HTTP |
| 2026-08-30 | Camada unificada implementada (`.editorconfig`, `.pre-commit-config.yaml`, `Makefile`, `ci-security.yml`, `pnpm-workspace.yaml`, `package.json`, `.env.example`) | Ver seção 5 |
| 2026-08-30 | `apps/api` (Go) escafoldado: `go.mod`, `cmd/api/main.go`, `internal/config`, `internal/db`, `internal/handlers/health.go`, `.golangci.yml` | Ver seção 2 |
| 2026-08-30 | Trocado padrão de `AGENTS.md` por pasta → um `AGENTS.md` único na raiz + `docs/modules/<app>/<módulo>.md` por módulo | Um `AGENTS.md` por pasta ficou fragmentado demais; regras centralizadas + docs por módulo dá o melhor dos dois |
| 2026-08-30 | Renomeado `docs/harness-proposal.md` → `docs/DECISIONS.md` | "harness-proposal" é um nome ruim pra um doc que já não é mais proposta, e sim decisão registrada |
| 2026-08-30 | Renomeado `docs/DECISIONS.md` → `docs/ARCHITECTURE.md` | Nome mais alinhado ao que o doc cobre (estrutura + decisões técnicas) |
| 2026-08-30 | Definidas convenções de código (tipagem sempre, OO mesmo em Go/Python, máx. 50 linhas/função, máx. 3-4 parâmetros, comentário mínimo, tudo em inglês), padrão de arquitetura em camadas (Handler→Service→Repository→Model) e padrão de testes — ver `AGENTS.md` para o detalhe e exemplos | Consistência entre as 3 stacks; facilita review e troca de dependência por fake/mock em teste |
| 2026-08-30 | `apps/api/.golangci.yml` migrado pro schema v2 do golangci-lint, com `funlen` (máx. 50 linhas) e `ireturn` (força "accept interfaces, return concrete types") | Torna as regras de tamanho de função e de tipagem/OO verificáveis por máquina, não só por review |

---

## 1. Visão geral (estrutura atual)

```
Asian-drama-indicator/
├── CLAUDE.md                     # aponta para AGENTS.md
├── AGENTS.md                     # fonte única de regras (todas as stacks)
├── .editorconfig
├── .pre-commit-config.yaml
├── Makefile
├── pnpm-workspace.yaml
├── package.json
├── .env.example
├── .github/workflows/ci-security.yml
├── docs/
│   ├── harness-proposal.md        # este arquivo
│   ├── templates/module.md         # template de doc de módulo
│   └── modules/
│       └── api/                    # config.md, db.md, health.md
├── apps/
│   ├── api/        # Go — feito (ver seção 2)
│   │   ├── go.mod
│   │   ├── .golangci.yml
│   │   ├── cmd/api/main.go
│   │   └── internal/{config,db,handlers,services,repositories,models}/
│   ├── ai/         # Python — planejado (ver seção 3)
│   └── web/        # TypeScript — planejado (ver seção 4)
├── packages/
│   ├── types/
│   └── utils/
└── infrastructure/
    ├── docker/
    └── scripts/
```

Cada `apps/*` fica auto-contido (gerenciador de dependências, lint e testes
próprios); a raiz só orquestra (pre-commit, CI, Makefile). Regras de
engenharia ficam centralizadas em `AGENTS.md`; documentação de cada módulo
fica em `docs/modules/<app>/<módulo>.md`, criada junto com o módulo.

---

## 2. Go (`apps/api`) — feito

**Stack:** Go 1.24+, `chi` (router), `sqlx` + `pgx/v5` (Postgres),
`golangci-lint`, `govulncheck`.

Estrutura, convenções e comandos completos: ver seção "Go (`apps/api`)" em
[`AGENTS.md`](../AGENTS.md). Documentação módulo a módulo:
[`docs/modules/api/`](./modules/api/).

**Pendência conhecida:** `go.sum` não foi gerado por aqui — a sandbox de
execução não tem acesso a `proxy.golang.org` nem a alguns domínios de
dependência transitiva. Rodar `cd apps/api && go mod tidy` localmente uma vez
resolve.

---

## 3. Python (`apps/ai`) — planejado

**Stack recomendada:** `uv` (gerenciador de pacotes/venv) + `ruff` (lint +
format) + `mypy` (type checking) + `pytest` + **FastAPI** (decidido: expõe
API HTTP consumida pelo `apps/api`).

**Estrutura (`src/` layout):**
```
apps/ai/
├── src/asian_drama_ai/
│   ├── __init__.py
│   ├── api/            # rotas FastAPI
│   ├── models/          # modelos de recomendação
│   ├── data/
│   └── config.py
├── tests/
├── pyproject.toml       # config única: ruff, mypy, pytest, deps
├── uv.lock
└── .python-version
```

**Segurança:**
| Ferramenta | Função | Onde roda |
|---|---|---|
| `bandit` (ou `ruff` regras `S`) | SQL injection, hardcoded secrets, crypto insegura | pre-commit + CI |
| `pip-audit` | CVEs conhecidas em dependências (mantido pela PyPA) | CI |
| `detect-secrets` | impede commit de credenciais | pre-commit |

Pre-commit sugerido: `ruff check --fix`, `ruff format`, `mypy`, `bandit`,
`detect-secrets-hook`.

---

## 4. TypeScript/JavaScript (`apps/web` + `packages/`) — planejado

**Gerenciador de workspace:** `pnpm` (decidido). Orquestração com Turborepo
**só quando** lint/test/CI começarem a ficar lentos — não desde o início.

**Estrutura:**
```
apps/web/               # app (Next.js/Vite — a decidir)
packages/
├── types/               # contratos compartilhados, idealmente gerados do
│                         # schema/OpenAPI do apps/api
└── utils/
pnpm-workspace.yaml       # já existe na raiz
tsconfig.base.json
```
`workspace:*` para referenciar pacotes locais; `exports` no `package.json` de
cada pacote para a fronteira pública.

**Lint/format:** ESLint 9 (flat config) + `typescript-eslint` +
`strictTypeChecked` + Prettier por último na cadeia. Alternativa mais simples:
Biome (lint+format num binário só).

**`tsconfig.json` estrito:**
```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUncheckedIndexedAccess": true
  }
}
```

**Segurança front-end:** CSP com nonce/hash; cookies `HttpOnly`+`Secure`+
`SameSite`; nunca token sensível em `localStorage`; validar tudo de novo no
back-end; `pnpm audit` no CI; CORS explícito no `apps/api` (sem wildcard com
credenciais).

---

## 5. Camada unificada — feito

- **`.pre-commit-config.yaml`**: hooks de Python (ruff, bandit,
  detect-secrets) + hooks locais chamando `golangci-lint` e `pnpm eslint
  --fix`/`prettier --write`.
- **`Makefile`**: `make install` / `dev-api` / `dev-ai` / `dev-web` / `lint` /
  `fmt` / `test` / `security`.
- **CI**: `.github/workflows/ci-security.yml` roda `govulncheck` + `pip-audit`
  + `pnpm audit` + `gitleaks` sobre o repo inteiro. Falta ainda: um workflow
  de CI "normal" por stack (`ci-api.yml`, `ci-ai.yml`, `ci-web.yml`) rodando
  lint+test com `paths:` filtrando por pasta — ainda não criado.
- **`.env.example`**: documenta as variáveis esperadas por app (sem valores
  reais).
- **`.editorconfig`**: consistência básica entre editores.
- **`pnpm-workspace.yaml` + `package.json` raiz**: prontos para quando
  `apps/web`/`packages/*` ganharem `package.json` próprio.

---

## 6. Documentação — feito

Trocamos o padrão inicial (um `AGENTS.md` por pasta de app) por:
- **`AGENTS.md`** único na raiz — todas as regras, todas as stacks.
- **`docs/templates/module.md`** — template de documentação de módulo.
- **`docs/modules/<app>/<módulo>.md`** — doc de cada módulo, criada no mesmo
  PR que o módulo. Já preenchido para `apps/api`: `config`, `db`, `health`.
- **Regra em `AGENTS.md`**: nenhum módulo novo é considerado pronto para
  review sem a doc correspondente; nenhuma decisão de harness é considerada
  aplicada sem atualizar este arquivo (`docs/harness-proposal.md`).

---

## 7. Próximas decisões em aberto

1. `apps/web`: Next.js ou Vite (ou outro)?
2. Vale criar `ci-api.yml`/`ci-ai.yml`/`ci-web.yml` (lint+test por stack) já,
   ou só quando cada stack estiver com código de verdade?
3. Ordem: Python (`apps/ai`) ou front (`apps/web`) agora?

---

### Fontes

**Python**
- [Python Project Setup 2026: uv + Ruff + Ty + Polars — KDnuggets](https://www.kdnuggets.com/python-project-setup-2026-uv-ruff-ty-polars)
- [How to Structure Python Projects in 2026 — Medium/AlgoMart](https://medium.com/algomart/how-to-structure-python-projects-in-2026-without-regretting-it-later-dcf388a108c6)
- [15 Python Security Tools Senior Developers Use in 2026 — Medium](https://medium.com/@inprogrammer/15-python-security-tools-senior-developers-trust-in-2026-8068bf5fe09d)

**Go**
- [Standard Go Project Layout — GitHub](https://github.com/golang-standards/project-layout)
- [Security Best Practices for Go Developers — go.dev](https://go.dev/doc/security/best-practices)
- [A Complete Guide to Linting Go Programs — Freshman.tech](https://freshman.tech/linting-golang/)

**TypeScript/JavaScript**
- [TypeScript Monorepo Best Practices for 2026 — hsb.horse](https://hsb.horse/en/blog/typescript-monorepo-best-practice-2026/)
- [15 Front-End Security Best Practices For 2026 — CloudSEK](https://www.cloudsek.com/knowledge-base/front-end-security-best-practices)
- [How to Configure ESLint and Prettier for TypeScript — OneUptime](https://oneuptime.com/blog/post/2026-02-03-eslint-prettier-typescript/view)
