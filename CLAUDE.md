# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Manutenção deste arquivo

Atualizar este arquivo sempre que:
- Uma nova feature for implementada
- A estrutura de diretórios for alterada
- Novas dependências relevantes forem adicionadas
- Padrões ou convenções do projeto mudarem

## Comandos Essenciais

```bash
npm run dev      # Servidor de desenvolvimento (http://localhost:3000)
npm run build    # Build de produção
npm run start    # Inicia servidor de produção
npm run lint     # Executa ESLint
```

## Arquitetura

Projeto Next.js com App Router, React 19, TypeScript e Tailwind CSS v4.

- **Framework**: Next.js 16 com App Router (`/src/app/`)
- **Estilização**: Tailwind CSS v4 via PostCSS — sem arquivo `tailwind.config.js` separado; configuração via `@theme` no CSS
- **Alias de importação**: `@/*` aponta para `./src/*`
- **Fontes**: Geist Sans e Geist Mono carregadas via `next/font/google` no layout raiz

### Estrutura de rotas

Segue convenções do App Router do Next.js:
- `src/app/layout.tsx` — layout raiz (metadados, fontes, estilos globais)
- `src/app/page.tsx` — página inicial
- `src/app/globals.css` — estilos globais com variáveis CSS para tema claro/escuro

### Padrões de componentes

- Componentes Server por padrão (App Router)
- Usar `"use client"` apenas quando necessário (interatividade, hooks de estado/efeito)
- Imagens otimizadas via `next/image`

## Autenticação — Clerk

- **SDK**: `@clerk/nextjs` (sempre usar a versão latest)
- **Middleware**: `src/proxy.ts` com `clerkMiddleware()` de `@clerk/nextjs/server` (Next.js 16 usa `proxy.ts`, não `middleware.ts`)
- **Provider**: `<ClerkProvider>` envolve o app em `src/app/layout.tsx`
- **Modo keyless**: Clerk funciona sem variáveis de ambiente — gera chaves temporárias automaticamente no primeiro start. Não é necessário criar conta ou configurar `.env` para começar.
- **Componentes de UI**: importar de `@clerk/nextjs` (`<SignInButton>`, `<SignUpButton>`, `<UserButton>`, `<SignedIn>`, `<SignedOut>`)
- **Funções server-side**: importar de `@clerk/nextjs/server` (ex: `auth()` com async/await)
- **Nunca usar**: `authMiddleware()` (obsoleto) ou importações de versões antigas

## UI — shadcn/ui

- **OBRIGATÓRIO**: Sempre usar shadcn/ui para novos componentes de interface. Nunca criar componentes UI do zero quando existe equivalente no shadcn.
- **CLI**: `npx shadcn@latest add <componente>` para adicionar novos componentes
- **Localização**: componentes ficam em `src/components/ui/`
- **Utilitários**: `src/lib/utils.ts` exporta `cn()` (helper para combinar classes Tailwind)
- **Config**: `components.json` na raiz define alias, estilo e tema
- **Cor base**: Neutral
- **Ícones**: `lucide-react` (já instalado como dependência do shadcn)
- **Dependências incluídas**: `clsx`, `tailwind-merge`, `class-variance-authority`, `radix-ui`

### Como adicionar componentes

```bash
npx shadcn@latest add button    # Adiciona Button
npx shadcn@latest add card      # Adiciona Card
npx shadcn@latest add input     # Adiciona Input
# Ver lista completa em: https://ui.shadcn.com/docs/components
```

### Padrão de uso

```typescript
import { Button } from "@/components/ui/button";
import { cn } from "@/lib/utils";
```

## Banco de Dados — Drizzle ORM + Neon

- **ORM**: `drizzle-orm` com adapter `drizzle-orm/neon-http`
- **Banco**: Neon (PostgreSQL serverless) via `@neondatabase/serverless`
- **Conexão**: `src/db/index.ts` — exporta `db` pronto para uso em Server Components e Server Actions
- **Schema**: `src/db/schema.ts` — define todas as tabelas usando `pgTable` de `drizzle-orm/pg-core`
- **Migrations**: pasta `./drizzle/` (gerada automaticamente pelo drizzle-kit)
- **Configuração**: `drizzle.config.ts` na raiz — carrega `.env.local` via dotenv
- **Variável de ambiente**: `DATABASE_URL` em `.env.local`

### Estrutura de tabelas

```
users (id TEXT do Clerk)
  └── workouts (user_id FK, cascade)
        └── workout_exercises (workout_id FK, cascade)  ←── exercises (catálogo global)
              └── sets (workout_exercise_id FK, cascade)
```

- **`users`**: id é o string do Clerk (ex: `"user_2abc..."`), sem auto-geração. Campos: `name`, `email`, `profile_url` (nullable), timestamps.
- **`exercises`**: catálogo global compartilhado entre todos os usuários. Campos: `name`, timestamps.
- **`workouts`**: sessão de treino do usuário. Campos: `user_id`, `name` (obrigatório), `start_at`, `completed_at` (nullable), timestamps.
- **`workout_exercises`**: junção entre `workouts` e `exercises`. Permite o mesmo exercício em múltiplos treinos. Campos: `workout_id`, `exercise_id`, `order_index`, timestamps.
- **`sets`**: séries realizadas em um exercício de um treino específico. Campos: `workout_exercise_id`, `set_number`, `reps`, `weight_kg` (numeric 6,2), timestamps.

Todos os timestamps são `TIMESTAMPTZ` (UTC). Todos os FKs têm `onDelete: "cascade"`.

### Comandos do banco

```bash
npm run db:push      # Aplica schema diretamente (desenvolvimento)
npm run db:generate  # Gera arquivos de migration
npm run db:migrate   # Executa migrations pendentes
npm run db:studio    # Abre Drizzle Studio (UI visual do banco)
```

### Padrão de uso

```typescript
// Server Component ou Server Action
import { db } from "@/db";
import { workoutsTable, exercisesTable, workoutExercisesTable, setsTable } from "@/db/schema";
```
