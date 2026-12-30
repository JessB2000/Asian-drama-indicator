# AGENTS.md — Asian-drama-indicator

Fonte única de regras de engenharia deste repositório, para qualquer agente de
IA (ou humano) que for mexer no código. Não existe `AGENTS.md` por pasta —
tudo fica aqui, e a documentação de cada módulo fica em `docs/modules/`.

## O que é o projeto

Aplicação web para recomendar dramas asiáticos para fãs.

## Estrutura do monorepo

| Pasta | Stack | Papel |
|---|---|---|
| `apps/api` | Go | API HTTP, acesso a Postgres via sqlx+pgx |
| `apps/ai` | Python | Serviço de recomendação, expõe API HTTP (FastAPI) consumida pelo `apps/api` |
| `apps/web` | TypeScript | Frontend |
| `packages/types` | TypeScript | Contratos/tipos compartilhados |
| `packages/utils` | TypeScript | Utilitários compartilhados |
| `infrastructure/docker` | — | Dockerfiles e docker-compose |
| `infrastructure/scripts` | — | Scripts de bootstrap/migração/seed |
| `docs/modules/` | — | Documentação viva de cada módulo (ver regra abaixo) |
| `docs/ARCHITECTURE.md` | — | Pesquisa e decisões de tooling/segurança já tomadas |

Cada `apps/*` é auto-contido (gerenciador de dependências, lint e testes
próprios); a raiz só orquestra (pre-commit, CI, Makefile).

## Comandos (Makefile na raiz)

- `make install` — instala dependências das 3 stacks
- `make dev-api` / `make dev-ai` / `make dev-web` — sobe cada serviço
- `make lint` / `make fmt` / `make test` / `make security` — roda nas 3 stacks

---

## Regra obrigatória: todo módulo novo vem documentado

Sempre que um módulo for criado — um pacote Go em `internal/`, um subpacote
Python em `src/asian_drama_ai/`, ou uma feature/componente isolado em
`apps/web`/`packages/*` — a mesma alteração (mesmo commit/PR) precisa incluir
um arquivo de documentação em:

```
docs/modules/<app>/<nome-do-modulo>.md
```

Exemplos: `docs/modules/api/config.md`, `docs/modules/ai/recommender.md`,
`docs/modules/web/drama-card.md`.

Use `docs/templates/module.md` como ponto de partida — copie o template e
preencha todas as seções (Propósito, API pública, Dependências, Configuração,
Notas de segurança, Como testar). Um PR que introduz um módulo sem essa doc
não está pronto para review. Quando o comportamento público de um módulo
muda (assinatura, endpoint, variável de ambiente), o doc correspondente é
atualizado no mesmo PR — documentação desatualizada é pior do que nenhuma.

---

## Regra obrigatória: toda mudança de harness atualiza `docs/ARCHITECTURE.md`

Sempre que uma decisão de tooling, dependência, estrutura de pasta ou
convenção mudar — nova ferramenta, versão de linter, escolha de gerenciador
de pacotes, novo workflow de CI, etc. — a mesma alteração (mesmo commit/PR)
precisa:

1. Adicionar uma linha na tabela de changelog no topo de
   [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) (data, mudança, motivo).
2. Atualizar a seção correspondente do documento (não deixar a seção antiga
   contradizendo o changelog).
3. Se a mudança afeta uma regra geral ou de stack, atualizar também a seção
   correspondente aqui no `AGENTS.md`.

Isso vale tanto para decisões grandes (trocar de gerenciador de pacotes)
quanto pequenas (adicionar um linter novo). "Vou documentar depois" não é
aceitável — a doc desatualizada é a fonte nº 1 de retrabalho num projeto com
3 stacks.

---

## Regras gerais (valem para as 3 linguagens)

- Nunca commitar `.env` ou segredos — use `.env.example` como referência de variáveis.
- Toda query SQL é parametrizada, nunca concatenada/interpolada.
- Rodar `make security` antes de abrir PR (govulncheck, bandit, pip-audit, pnpm audit).
- `pre-commit install` uma vez por clone — lint/format/detecção de segredos já rodam no commit.
- Validação de dado sensível é sempre replicada no back-end, mesmo quando o front já valida.

---

## Convenções de código (todas as linguagens)

Regras de estilo que valem para Go, Python e TypeScript igualmente. Detalhes
e exemplos específicos de cada linguagem estão nas seções mais abaixo.

### Idioma: tudo em inglês

Nome de arquivo, pacote/módulo, classe, função, variável e comentário —
sempre em inglês. `AGENTS.md`, `docs/` e a conversa do PR podem ficar em
português; **código e mensagens de commit são sempre em inglês**, sem
exceção.

### Tipagem sempre, mesmo em funções triviais

Toda função/método declara tipo de entrada e saída explícitos, mesmo quando
o compilador/interpretador consegue inferir sozinho — inclusive numa função
de uma linha:

```go
// good
func IsEven(n int) bool {
    return n%2 == 0
}
```
```python
# good
def is_even(n: int) -> bool:
    return n % 2 == 0
```
```typescript
// good
function isEven(n: number): boolean {
  return n % 2 === 0;
}
```

`any` (TypeScript) e `interface{}`/`any` sem necessidade real (Go) são
proibidos — a alternativa de cada linguagem está na seção correspondente.

### Funções pequenas, com poucos parâmetros

- Máximo de **50 linhas** por função/método — passou disso, ela está fazendo
  mais de uma coisa; extraia.
- No máximo **3–4 parâmetros posicionais** — a partir disso, agrupe num
  objeto/struct/dataclass de configuração (`Options`, `Params`, `Config`).
- Uma função faz uma coisa só; o nome dela diz exatamente o quê.

### Sempre orientação a objetos — inclusive em Go e Python

Comportamento e o estado que ele manipula vivem juntos. Nada de função solta
recebendo uma conexão de banco ou um client HTTP como parâmetro quando existe
uma responsabilidade clara pra encapsular (`Service`, `Repository`, entidade
de domínio).

- **Go** não tem classes, mas tem o equivalente: `struct` + métodos +
  `interface` pro contrato. "OO em Go" = usar isso sempre que há estado e
  comportamento relacionados — ver exemplos na seção Go.
- **Python** tem classes de verdade — use para qualquer coisa com estado
  (services, repositories, entidades). `dataclass` pra objetos de dado
  simples, `Protocol`/`ABC` pra contratos — ver seção Python.
- **TypeScript** também tem classes de verdade — mesmo motivo. Função solta
  só pra utilitário puro e sem estado (`packages/utils`).

### Comentários: o mínimo necessário

- **Nunca** comentário de cabeçalho de arquivo/módulo
  (`// ---- User Service ----`, `"""This module handles..."""`) — o nome do
  arquivo e da função já dizem isso.
- Comentário curto só quando explica o **porquê**, não o **o quê** (o código
  já mostra o quê). Se precisar de mais de 1-2 linhas pra explicar uma
  decisão, ou o código deveria ficar mais simples, ou isso é material pra
  `docs/modules/`, não pra comentário inline.
- Nada de código morto comentado "pra caso precise depois" — é pra isso que
  o `git log` existe.

### Commits: Conventional Commits, em inglês

Formato: `<type>(<scope>): <description>`, sempre em inglês.

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Só documentação (inclui `AGENTS.md`, `docs/`) |
| `style` | Formatação, sem mudança de comportamento |
| `refactor` | Reorganização de código sem mudar comportamento |
| `perf` | Melhoria de performance |
| `test` | Adição/ajuste de teste |
| `chore` | Tarefa auxiliar, config, dependência |
| `ci` | Mudança em pipeline de CI |
| `build` | Mudança em build/empacotamento |

```
feat(api): add recommendation endpoint
fix(web): correct drama card overflow on mobile
docs(agents): document module documentation rule
```

Mudança que quebra compatibilidade leva `BREAKING CHANGE:` no rodapé do
commit. Fontes:
[Conventional Commits — guia completo](https://guilhermemaker.substack.com/p/conventional-commits-o-guia-completo),
[especificação oficial](https://www.conventionalcommits.org/).

---

## Padrão de arquitetura (todas as stacks)

As 3 stacks seguem a mesma forma: camadas com responsabilidade única,
dependendo sempre "pra dentro" (a camada externa depende da interna, nunca o
contrário).

```
Handler/Controller/Router  →  Service  →  Repository  →  Model/Entity
   (HTTP, validação            (regra de     (acesso a       (dados de
    de entrada)                 negócio)      dados)          domínio)
```

- **Handler/Controller** — só traduz request↔response. Não conhece SQL, não
  toma decisão de negócio.
- **Service** — regra de negócio; orquestra um ou mais repositories. Recebe
  as dependências via injeção no construtor — nunca instancia sozinho.
- **Repository** — única camada que sabe que existe um banco/API externa.
  Exposta como interface/`Protocol`, pro Service depender da abstração, não
  da implementação (facilita trocar por fake/mock no teste).
- **Model/Entity** — dado de domínio, com os invariantes que fazem sentido
  ali (ex: um `Drama` sempre tem `title` não-vazio).

| Camada | Go (`apps/api`) | Python (`apps/ai`) | TS (`apps/web`) |
|---|---|---|---|
| Handler | `internal/handlers` | rotas FastAPI (`api/`) | páginas/rotas |
| Service | `internal/services` | `services/` | hooks/services |
| Repository | `internal/repositories` | `data/` | cliente de API |
| Model | `internal/models` | `models/` | `packages/types` |

Regra prática: um Service nunca importa driver de banco/HTTP client
diretamente — ele recebe uma interface no construtor.

---

## Padrão de testes (todas as stacks)

- Todo módulo público (o que a regra de documentação acima exige) tem pelo
  menos um teste cobrindo o caminho feliz e um caminho de erro.
- Teste depende de **interface**, não de implementação — é a injeção via
  interface (regra de arquitetura acima) que viabiliza isso: no teste, troca
  a dependência real por um fake/mock, sem tocar rede/banco de verdade.
- Nome do teste descreve comportamento, não implementação — ex:
  `TestHealth_ReturnsDegraded_WhenDBIsDown`,
  `test_load_raises_when_dsn_missing`,
  `it("trims trailing whitespace")`.

**Go** — `_test.go` ao lado do arquivo testado; tabela de casos
(table-driven) quando há mais de 2-3 cenários:
```go
func TestIsEven(t *testing.T) {
    cases := []struct {
        name string
        in   int
        want bool
    }{
        {"zero is even", 0, true},
        {"one is odd", 1, false},
    }

    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            if got := IsEven(tc.in); got != tc.want {
                t.Errorf("IsEven(%d) = %v, want %v", tc.in, got, tc.want)
            }
        })
    }
}
```

**Python** — `pytest`, `tests/` espelhando `src/`; `@pytest.mark.parametrize`
no lugar de várias funções quase iguais.

**TypeScript** — Vitest/Jest, `*.test.ts` ao lado do código; componente
testado pelo comportamento visível (o que o usuário vê/faz), não por detalhe
de implementação interna.

---

## Go (`apps/api`)

**Stack:** Go 1.24+, [chi](https://github.com/go-chi/chi) (router), `sqlx` +
`pgx/v5` (Postgres), `golangci-lint`, `govulncheck`.

**Estrutura:**
- `cmd/api` — entrypoint fino: só monta dependências e sobe o servidor. Sem regra de negócio.
- `internal/config` — variáveis de ambiente (`API_PORT`, `DATABASE_URL`).
- `internal/db` — abre e valida o pool de conexão.
- `internal/handlers` — camada HTTP fina; delega para `services`.
- `internal/services` — regras de negócio.
- `internal/repositories` — acesso a dados.
- `internal/models` — structs de domínio.

`internal/` não pode ser importado fora deste módulo — reforçado pelo próprio
compilador Go.

**Convenções:**
- `context.Context` como primeiro parâmetro em toda função que faz I/O.
- Erros: `fmt.Errorf("...: %w", err)` para preservar a cadeia.
- Novas rotas não recebem `*sqlx.DB` direto no handler — injete um
  `service`/`repository`.

**Tipagem e OO em Go:** nada de `interface{}`/`any` sem necessidade real —
prefira o tipo concreto ou um generic (Go 1.18+). Siga "accept interfaces,
return structs": função recebe uma interface pequena (só os métodos que
usa), e devolve um tipo concreto. Interface grande demais é sinal de que
deveria ser quebrada em várias pequenas (Interface Segregation).

```go
// DramaRepository is the only thing DramaService needs from persistence —
// keep it small, only the methods actually called.
type DramaRepository interface {
    FindByID(ctx context.Context, id string) (Drama, error)
}

type DramaService struct {
    repo DramaRepository
}

func NewDramaService(repo DramaRepository) *DramaService {
    return &DramaService{repo: repo}
}

func (s *DramaService) GetTitle(ctx context.Context, id string) (string, error) {
    drama, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return "", fmt.Errorf("finding drama: %w", err)
    }
    return drama.Title, nil
}
```

O `.golangci.yml` já reforça isso com `funlen` (função > 50 linhas falha o
lint) e `ireturn` (função retornando interface em vez de tipo concreto falha
o lint).

**Comandos** (dentro de `apps/api`):
```
go mod tidy          # rodar localmente — CI/sandbox não acessa proxy.golang.org
golangci-lint run ./...
go test ./... -race
govulncheck ./...
```

**Antes de abrir PR:** lint limpo, testes com `-race` passando, `govulncheck`
sem vulnerabilidades novas.

---

## Python (`apps/ai`) — planejado

> Serviço ainda não escafoldado. Atualize esta seção com as convenções reais
> assim que o serviço existir; a pesquisa completa está em
> `docs/ARCHITECTURE.md`.

**Stack planejada:** `uv` (deps/venv) + `ruff` (lint+format) + `mypy` (tipos)
+ `pytest` + FastAPI (expõe API HTTP consumida pelo `apps/api`).

**Estrutura planejada:**
```
apps/ai/
├── src/asian_drama_ai/{api,models,data}/, config.py
├── tests/
├── pyproject.toml   # config única: ruff, mypy, pytest, deps
└── uv.lock
```

**Convenções planejadas:** type hints obrigatórias em toda função, mesmo
privada (`mypy --strict`); segredos/chaves de modelo sempre via variável de
ambiente, nunca hardcoded.

**Tipagem e OO em Python:** `Protocol` para contrato ("o que o objeto faz"),
`dataclass` para objeto de dado, classe comum para o que tem estado +
comportamento (Service, Repository). `ABC` só quando várias implementações
precisam compartilhar lógica de verdade, não só assinatura.

```python
from dataclasses import dataclass
from typing import Protocol


@dataclass
class Drama:
    id: str
    title: str


class DramaRepository(Protocol):
    def find_by_id(self, drama_id: str) -> Drama: ...


class DramaService:
    def __init__(self, repo: DramaRepository) -> None:
        self._repo = repo

    def get_title(self, drama_id: str) -> str:
        return self._repo.find_by_id(drama_id).title
```

`pyproject.toml` planejado com `mypy` em modo estrito
(`disallow_untyped_defs = true`) e regras do `ruff` para forçar isso desde o
lint (`ANN` — annotations obrigatórias, `PLR0913` — função com parâmetro
demais).

**Segurança planejada:** `bandit`, `pip-audit`, `detect-secrets` (já no
`.pre-commit-config.yaml` da raiz).

**Comandos planejados:**
```
cd apps/ai && uv sync
uv run ruff check . && uv run mypy src && uv run pytest
uv run uvicorn asian_drama_ai.api.main:app --reload
```

---

## TypeScript (`apps/web` + `packages/`) — planejado

> App ainda não escafoldado. Atualize esta seção com as convenções reais
> assim que o app existir; a pesquisa completa está em
> `docs/ARCHITECTURE.md`.

**Stack planejada:** `pnpm` workspaces (raiz já tem `pnpm-workspace.yaml`) +
ESLint 9 flat config + `typescript-eslint` (`strictTypeChecked`) + Prettier +
TypeScript estrito. Turborepo só entra quando lint/build/test começarem a
ficar lentos.

**Estrutura planejada:** `packages/types` (contratos, idealmente gerados do
schema/OpenAPI do `apps/api`) e `packages/utils` referenciados via
`workspace:*`.

**Convenções planejadas:** `tsconfig.json` com `strict`, `noImplicitAny`,
`strictNullChecks`, `noUnusedLocals`, `noUncheckedIndexedAccess`.

**Tipagem e OO em TypeScript:** `any` proibido — regra `eslint`
`@typescript-eslint/no-explicit-any: error` já planejada. Quando o formato
não é conhecido de antemão, usar `unknown` + type guard, nunca `any` pra
"resolver depois". Classe pra qualquer coisa com estado/dependência
injetada; `interface` pro contrato.

```typescript
interface Drama {
  id: string;
  title: string;
}

interface DramaRepository {
  findById(id: string): Promise<Drama>;
}

class DramaService {
  constructor(private readonly repo: DramaRepository) {}

  async getTitle(id: string): Promise<string> {
    const drama = await this.repo.findById(id);
    return drama.title;
  }
}
```

ESLint planejado também com `max-lines-per-function: [error, 50]` e
`max-params: [error, 4]`, pra tornar as duas regras de tamanho de função e
número de parâmetros verificáveis por máquina, não só por review.

**Segurança planejada:** CSP com nonce/hash, cookies `HttpOnly`+`Secure`+
`SameSite`, nunca token sensível em `localStorage`, CORS explícito, `pnpm
audit` no CI.

---

## Pesquisa e decisões

Alternativas consideradas e fontes para cada stack:
[`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).
