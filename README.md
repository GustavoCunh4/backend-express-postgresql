# Backend Express + PostgreSQL

API de tarefas com autenticação por JWT, feita em Node.js/TypeScript com Express 5 e PostgreSQL (driver `pg`, sem ORM). Cada usuário registra, faz login e gerencia as próprias tarefas — título, status, prioridade, data de vencimento — protegidas por token.

É a metade Postgres de um exercício em dois bancos: a mesma API rodando sobre PostgreSQL aqui e sobre MongoDB no repo irmão (`backend-express-mongodb`). Aqui as tabelas (`users`, `tasks`) e os índices são criados por uma migração idempotente que roda na primeira conexão (`src/database/connection.ts`) — não uso Prisma/Drizzle nem uma ferramenta de migration versionada, é `CREATE TABLE IF NOT EXISTS` puro. Funciona para o tamanho do projeto, mas não escala como processo: numa aplicação real eu trocaria isso por migrations versionadas (Drizzle, por exemplo) no primeiro momento em que o schema precisasse mudar em produção sem downtime.

## Como está organizado

`src/routes` separa rotas públicas de rotas atrás do `authMiddleware`; `controllers` traduzem HTTP para chamada de serviço; `services/task.service.ts` monta as queries parametrizadas (sem interpolação de string — os filtros de listagem viram `$1`, `$2` etc.) e checa que a tarefa pertence a quem está pedindo antes de deixar ler, atualizar ou apagar; `database/connection.ts` mantém o pool de conexões e roda a migração inicial. Tem um endpoint `/_debug/db` com o estado do pool e a URI mascarada, habilitado só fora de produção.

O frontend é o de `public/` — HTML, CSS e um `app.js` sem framework, servido estático pelo próprio Express. Não existe uma SPA em React/Vite nesse repo; se um dia eu construir uma, entra como projeto separado.

## Rodando local

```bash
npm install
npm run dev
```

Precisa de um PostgreSQL acessível — local ou em algum provedor gerenciado (Neon, Supabase, Render). Copie `.env.example` para `.env` e preencha:

- `PORT` — porta do servidor (padrão 3000)
- `NODE_ENV` — `development` usa `DATABASE_URL`, `production` usa `DATABASE_URL_PROD`
- `DATABASE_URL` / `DATABASE_URL_PROD` — string de conexão do Postgres
- `PG_SSL` / `PG_SSL_REJECT_UNAUTHORIZED` — só se o provedor exigir TLS
- `JWT_SECRET` — chave de assinatura do token (obrigatório)
- `JWT_EXPIRES` — validade do token (padrão `1h`)

Sem `DATABASE_URL` a conexão falha na inicialização; sem `JWT_SECRET` o login recusa a assinar o token.

Subir um Postgres local rápido com Docker:

```bash
docker run -d --name fsmp-postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_DB=fullstack_mini_projeto \
  -p 5432:5432 \
  postgres:16
```

## Deploy

Vercel, via `api/index.ts` (handler serverless que reaproveita a conexão entre invocações) e `vercel.json`. As variáveis de produção são as mesmas do `.env`, definidas no painel da Vercel.

## Testando

`npm run smoke` roda um fluxo ponta a ponta (registro, login, CRUD de tarefa) contra um Postgres local usando Supertest — é o mais próximo de teste automatizado que esse projeto tem hoje. `requests/` também tem uma coleção pro Insomnia com os casos de sucesso e erro de cada rota, útil pra explorar manualmente.

## O que eu mudaria hoje

Trocaria a migração inline por uma ferramenta de migration de verdade assim que o schema precisasse evoluir com dado em produção. Cobriria os services com Vitest além do smoke test, que hoje é só um roteiro feliz. E, como no repo Mongo, encurtaria a validade do JWT com um fluxo de refresh — 1h fixo sem revogação é aceitável pra estudo, não pra produção.
