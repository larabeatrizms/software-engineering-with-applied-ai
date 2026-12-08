# Recomendador de Músicas com LangGraph

CLI conversacional que recomenda músicas e persiste duas camadas de memória: histórico da thread no PostgreSQL (checkpointer LangGraph) e preferências do usuário em SQLite relacional. Não usa vector store nem embeddings.

## O que o projeto faz

- Conversa em português via OpenRouter, com saída estruturada (Zod): mensagem + extração de preferências.
- Isola cada sessão por `thread_id` no checkpointer Postgres.
- Guarda nome, idade, gêneros e bandas por `user_id` em `preferences.db`, compartilhado entre threads do mesmo usuário.
- Sumariza o histórico quando o número de mensagens atinge o limite e remove mensagens antigas do estado.

## Pré-requisitos

- Node.js `>= 24.10.0` (TypeScript via `--experimental-strip-types`)
- Docker (PostgreSQL para o checkpointer)
- Chave de API do [OpenRouter](https://openrouter.ai/)

## Setup

```bash
npm install
cp .env.example .env   # preencha OPENROUTER_API_KEY
npm run docker:up
```

O Postgres sobe em `localhost:5432`, banco `song_recommender`, usuário `postgres`, senha `mysecretpassword` (ver `docker-compose.yml` e `src/config.ts`).

Variáveis em `.env`:

```env
OPENROUTER_API_KEY=sk-or-v1-...
OPENROUTER_HTTP_REFERER=http://localhost:3000
OPENROUTER_X_TITLE=Song-Recommender
```

`OPENROUTER_HTTP_REFERER` e `OPENROUTER_X_TITLE` existem no `.env.example`; o cliente LLM hoje lê principalmente `OPENROUTER_API_KEY` em `src/config.ts`. LangSmith (`LANGSMITH_API_KEY`, `LANGCHAIN_TRACING_V2`, `LANGCHAIN_PROJECT`) é opcional para tracing.

## Uso

```bash
npm run chat:erickwendel   # --user erickwendel
npm run chat:ana           # --user ana
```

Equivalente:

```bash
node --experimental-strip-types --env-file .env src/index.ts --user <id>
```

Sem `--user`, o CLI usa `anonymous`. Cada execução cria um `thread_id` `{userId}-{timestamp}`. Preferências já salvas para aquele `userId` são carregadas e a IA inicia a conversa com esse contexto.

Sair: `exit`.

Studio LangGraph:

```bash
npm run langgraph:serve
```

O grafo exportado está em `langgraph.json` (`./src/graph/factory.ts:graph`).

## Arquitetura

```
START → chat → savePreferences? → summarize? → END
```

Depois de `chat`:

- há `extractedPreferences` → `savePreferences`
- senão, se `needsSummarization` → `summarize`
- senão → `END`

Depois de `savePreferences`: sumariza se necessário; senão termina. `summarize` sempre vai para `END`.

### Estado (`src/graph/graph.ts`)

| Campo                  | Função                                                                                |
| ---------------------- | ------------------------------------------------------------------------------------- |
| `messages`             | Histórico da thread (reducer de mensagens LangGraph)                                  |
| `userContext`          | Texto de preferências já conhecidas, injetado no system prompt                        |
| `extractedPreferences` | Preferências extraídas na última resposta do LLM                                      |
| `needsSummarization`   | `true` quando `messages.length >= maxMessagesToSummary` (hoje `2` em `src/config.ts`) |
| `conversationSummary`  | Último resumo estruturado                                                             |
| `userId`               | Identificador do usuário (também vem de `runtime.context.userId`)                     |

### Nós

- **chat** (`src/graph/nodes/chatNode.ts`): monta prompts, chama o LLM com `ChatResponseSchema`, anexa `AIMessage`, marca extração e sumarização.
- **savePreferences** (`src/graph/nodes/savePreferencesNode.ts`): `mergePreferences` no SQLite; limpa `extractedPreferences`.
- **summarize** (`src/graph/nodes/summarizationNode.ts`): `SummarySchema`, `storeSummary` no SQLite, `RemoveMessage` em tudo menos as 2 últimas mensagens.

Rotas: `src/graph/nodes/edgeConditions.ts`.

### LLM

`OpenRouterService` usa `ChatOpenAI` com `baseURL` `https://openrouter.ai/api/v1` e `createAgent` + `providerStrategy` para structured output. Modelo padrão: `arcee-ai/trinity-large-preview:free`.

Prompts estão em TypeScript (`src/prompts/v1/chatResponse.ts`, `summarization.ts`), não em arquivos `.txt`.

## Memória (duas camadas)

### 1. Conversa — PostgreSQL (`PostgresSaver` + `PostgresStore`)

`src/services/memoryService.ts` configura checkpointer e store a partir de `config.memory.dbUri`. O grafo é compilado com os dois.

O checkpointer persiste o estado da thread (incluindo `messages`). Invocar de novo com o mesmo `thread_id` continua a conversa.

`PostgresStore` é passado no `compile()`, mas as preferências do usuário **não** são gravadas nele.

### 2. Preferências — SQLite relacional (Knex + better-sqlite3)

`PreferencesService` cria a tabela `user_preferences`:

- `user_id` (único)
- `name`, `age`
- `favorite_genres`, `favorite_bands` (JSON)
- `key_preferences`, `important_context`
- `updated_at`

Leitura é lookup por `user_id`, não busca semântica. Arquivo padrão: `./preferences.db`.

`mergePreferences` une gêneros/bandas (set) e concatena contexto (mood, listening context). `storeSummary` sobrescreve campos a partir do resumo da conversa. `getBasicInfo` formata o texto usado no system prompt.

## Estrutura

```
src/
  config.ts
  index.ts                      # CLI readline
  graph/
    graph.ts                    # StateGraph + compile
    factory.ts                  # wiring + export para LangGraph CLI
    nodes/
      chatNode.ts
      savePreferencesNode.ts
      summarizationNode.ts
      edgeConditions.ts
  prompts/v1/
    chatResponse.ts
    summarization.ts
  services/
    memoryService.ts            # PostgresSaver / PostgresStore
    openrouterService.ts
    preferencesService.ts       # SQLite via Knex
tests/
  chat.e2e.test.ts
docker-compose.yml
langgraph.json
.env.example
```

## Testes

```bash
npm test
npm run test:dev
```

`tests/chat.e2e.test.ts` usa `node:test`, LLM real, Postgres (mesmo URI do app) e SQLite em `./test-preferences.db`. A maior parte dos casos (extração, sumarização, nova sessão, threads cruzadas) está comentada. Há um teste ativo que dispara várias mensagens na mesma invocação.

## Scripts

| Script                          | Comando               |
| ------------------------------- | --------------------- |
| `docker:up`                     | Sobe o Postgres       |
| `docker:down`                   | Para o Postgres       |
| `docker:logs`                   | Logs do container     |
| `chat:erickwendel` / `chat:ana` | CLI com `--user`      |
| `test` / `test:dev`             | Testes e2e            |
| `langgraph:serve`               | LangGraph CLI (`dev`) |

Licença

MIT
