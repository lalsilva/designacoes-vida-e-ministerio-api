# GEMINI.md — `designacoes-vida-e-ministerio-api`

API REST responsável por orquestrar casos de uso, persistência, contratos HTTP e integrações do Sistema de Designações JW (regras S-38).

## Princípio Central & Contrato com o Core
- **Proibição de duplicação de domínio:** A API **nunca** deve reimplementar regras de negócio S-38 nem duplicar interfaces do domínio. Toda lógica de elegibilidade, conflitos de agenda e ranqueamento pertence a `@lalsilva/designacoes-vida-e-ministerio-core` (GitHub Packages, CommonJS).
- **Descoberta de contratos:** Antes de usar ou estender tipos, validadores ou sugestões, inspecione o `dist/index.d.ts` do pacote instalado (ou o repositório irmão no workspace). Se faltar um campo ou regra de domínio, sinalize que a mudança deve começar no `core`.
- **Registry e segredos:** `.npmrc` na raiz mapeia `@lalsilva:registry=https://npm.pkg.github.com`. Nunca commitar tokens de autenticação (usados apenas via `~/.npmrc` local ou `NODE_AUTH_TOKEN` no CI).

## Stack & Decisões de Runtime
- **Runtime e pacotes:** Node.js 22+ LTS, TypeScript 6 (`strict: true`, `noUncheckedIndexedAccess: true`) e **`pnpm`** (nunca usar `npm` ou `yarn`).
- **Sistema de módulos:** CommonJS (sem `"type": "module"` no `package.json`). `tsconfig.json` usa `module: "nodenext"`, `moduleResolution: "nodenext"`, `rootDir: "./"` (sem `baseUrl`). `tsconfig.build.json` sobrescreve `rootDir: "./src"` e exclui `tests/`.
- **HTTP:** NestJS 12 com Fastify Adapter (`@nestjs/platform-fastify`) e builder SWC (`nest-cli.json` com `typeCheck: true`). Bind em `0.0.0.0` com `app.enableShutdownHooks()`.
- **Banco e ORM:** PostgreSQL 17 (Docker Compose) + Drizzle ORM + Drizzle Kit (`drizzle/` versionado no Git).
- **Validação:** Exclusivamente **Zod v4** (`zod@^4`) para payloads HTTP e `env.schema.ts` (usar APIs compatíveis com v4; nunca usar `class-validator` ou `class-transformer`).
- **Testes:** Vitest 4 + `unplugin-swc` (`module: { type: 'es6' }`) + `vite-tsconfig-paths`, com **`globals: false`** (importar explicitamente `describe`, `it`, `expect`, `vi`, etc. de `'vitest'`):
  - `tests/unit/**/*.spec.ts`: repositórios in-memory, sem container DI do NestJS nem banco.
  - `tests/integration/**/*.spec.ts`: ainda sem config/script dedicado; quando criados, usarão `vitest.config.integration.ts` + `pnpm test:integration` (`fileParallelism: false`) contra PostgreSQL real no Docker.
  - `tests/e2e/**/*.spec.ts`: `vitest.config.e2e.ts` (`fileParallelism: false`), usando `app.inject()` do Fastify.
- **Qualidade e estilo:** Oxlint + `oxlint-tsgolint` (`.oxlintrc.json` com `typescript/no-floating-promises: "error"`) e Prettier (`.prettierrc`: `singleQuote: true`, `trailingComma: "all"`). Mesmo com `no-explicit-any` desligado no Oxlint, evitar `any` e preferir tipagem estrita ou `unknown`.

## Clean Architecture & Estrutura
NestJS atua estritamente como infraestrutura e *Composition Root*.

```text
src/
├── application/              # TypeScript PURO (ZERO NestJS, ZERO Drizzle, ZERO Zod)
│   ├── errors/               # Erros puros de aplicação
│   ├── ports/repositories/   # Contratos de repositório (IPublisherRepository, etc.)
│   └── use-cases/            # Orquestração: busca via ports -> chama `core` -> persiste
├── infra/                    # Adaptadores concretos
│   ├── config/               # Validação de env com Zod (`env.schema.ts`)
│   ├── database/drizzle/     # `schema/`, `mappers/`, `repositories/`, `drizzle.module.ts`, `drizzle.service.ts`
│   ├── http/                 # `controllers/`, `pipes/` (Zod), `filters/` (erro -> HTTP status)
│   └── modules/              # Composition Root (instancia use cases via `useFactory`)
├── app.module.ts
└── main.ts
```

### Regras Arquiteturais Obrigatórias
1. **Fluxo de dependência:** `infra` → `application` → `core`. Nunca invertido.
2. **Desacoplamento do framework:** Em `src/application/`, **não** usar `@Injectable()` nem lançar exceções HTTP do NestJS (`BadRequestException`, `NotFoundException`, etc.). Instanciar use cases em `src/infra/modules/` via `useFactory` e traduzir erros para HTTP exclusivamente em `src/infra/http/filters/`.
3. **Mappers explícitos e UTC:** `src/infra/database/drizzle/mappers/` deve converter explicitamente linhas do banco de/para as interfaces do `core`, preservando datas sempre em **UTC** entre Zod, Drizzle e `core`.

## Contrato de Erros & Payload HTTP (`feature/http-foundation`)
Padrão arquitetural definido para implementação na branch `feature/http-foundation` e uso obrigatório em todos os endpoints:

- **`src/application/errors/` (TypeScript puro, sem HTTP status):**
  - Classe base `ApplicationError extends Error` com `code: string` e `details?: unknown`.
  - Subclasses semânticas: `ResourceNotFoundError`, `ConflictError` e `DomainRuleViolationError` (carrega `reasons: ValidationReasonCode[]` coletados do `IValidationResult.reasonCode` do `core`).
- **`src/infra/http/filters/` (tradução global para HTTP):**
  - `ZodError` → `400 Bad Request` (incluindo array `issues` com erros de campo formatados).
  - `ResourceNotFoundError` → `404 Not Found`.
  - `ConflictError` → `409 Conflict`.
  - `DomainRuleViolationError` → `422 Unprocessable Entity`.
  - Erros inesperados → `500 Internal Server Error` (nunca vazar stack trace ou detalhes internos).
- **Formato de resposta JSON:** `code` e `reasons` são o contrato estável para i18n no consumidor; `message` é apenas descrição técnica em inglês:

```json
{
  "statusCode": 422,
  "code": "DOMAIN_RULE_VIOLATION",
  "message": "Publisher is not eligible for this assignment.",
  "reasons": ["GENDER_MISMATCH", "INSUFFICIENT_PRIVILEGE"]
}
```

## Comandos do Projeto (`package.json`)
- **Checagem de tipos:** `pnpm typecheck`
- **Build:** `pnpm build`
- **Lint (type-aware) e formatação:** `pnpm exec oxlint --type-aware src tests` e `pnpm exec prettier --check "src/**/*.ts" "tests/**/*.ts"` *(atualizar para `pnpm lint` e `pnpm format:check` quando os scripts forem adicionados ao `package.json`)*.
- **Testes unitários (rápidos, 100% em memória):** `pnpm test` (`vitest run`, restrito a `tests/unit/**/*.spec.ts`). Pode ser executado livremente a qualquer ciclo sem Docker/PostgreSQL.
- **Testes E2E:** `pnpm test:e2e` (`vitest.config.e2e.ts`, sequencial).
- **Cobertura:** `pnpm test:cov`
- **Banco / Migrations:** `pnpm db:generate` (gerar migration) e `pnpm db:migrate` (aplicar migrations). `pnpm db:push` e `pnpm db:studio` apenas sob solicitação explícita.

## Gitflow, Convenções & Conduta do Agente
- **Idiomas:** Conversa no chat em **português**; código, tipos, JSDoc, comentários, commits e documentação do repositório em **inglês**.
- **Gitflow:** `main`, `develop`, `feature/*` (integrar na `develop` com `git merge --no-ff`).
- **Commits:** Granulares e atômicos seguindo Conventional Commits (`feat:`, `fix:`, `chore:`, `test:`, `docs:`, `refactor:`).
- **Verificação obrigatória:** Ao concluir alterações, rodar:
  `pnpm exec oxlint --type-aware src tests && pnpm exec prettier --check "src/**/*.ts" "tests/**/*.ts" && pnpm typecheck && pnpm build && pnpm test`
  (e `pnpm test:e2e` quando alterar rotas, pipes, filters ou persistência), garantindo 100% de aprovação.
- **Aprovação prévia e travas:**
  - Apresentar um plano curto antes de editar mais de 2 arquivos.
  - Nunca editar migrations já commitadas em `drizzle/`; sempre gerar uma nova migration com `pnpm db:generate`.
  - Nunca executar `git push`, `pnpm db:push`, comandos destrutivos de banco ou alterar `.env*` sem confirmação explícita.