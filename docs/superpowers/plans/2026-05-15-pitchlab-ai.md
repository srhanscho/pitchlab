# PitchLab AI — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Construir el MVP completo de PitchLab AI: auth, dashboard, editor con 11 secciones, 5 acciones de IA con Gemini + fallback mock, y vista pública `/p/[slug]`.

**Architecture:** Next.js App Router con Server Actions para mutaciones, API Routes para Gemini (server-side), Prisma como ORM sobre Supabase PostgreSQL, Supabase Auth con middleware para proteger rutas privadas.

**Tech Stack:** Next.js 14 App Router · React · TypeScript · Tailwind CSS · Prisma · Supabase PostgreSQL · Supabase Auth (`@supabase/ssr`) · Gemini (`@google/genai`) · Vercel

---

## Fase 1 — Setup del proyecto

**Objetivo:** Repositorio inicializado, estructura de carpetas lista, variables de entorno documentadas.

### Archivos creados
```
pitchlab/
├── .env.example
├── .env.local                  ← no se sube a git
├── .gitignore
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── src/
    ├── app/
    │   ├── layout.tsx
    │   ├── page.tsx            ← landing placeholder
    │   └── globals.css
    ├── lib/
    │   ├── prisma.ts           ← singleton PrismaClient
    │   └── supabase/
    │       ├── client.ts       ← createBrowserClient
    │       └── server.ts       ← createServerClient
    └── types/
        └── pitch.ts            ← tipos compartidos (Stage, PitchType, Pitch)
```

### Dependencias a instalar
```
npx create-next-app@latest pitchlab --typescript --tailwind --app --src-dir --import-alias "@/*"
npm install @supabase/ssr @supabase/supabase-js
npm install prisma @prisma/client
npm install @google/genai
npm install @types/node
npx prisma init
```

### Variables de entorno (`.env.example`)
```
DATABASE_URL=postgresql://...         # pooled (Supabase → Settings → Database → Connection pooling)
DIRECT_URL=postgresql://...           # direct (para migraciones)
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
GEMINI_API_KEY=AIza...
```

### Validaciones de la fase
- `npm run dev` arranca sin errores en `localhost:3000`
- `npx prisma studio` abre sin errores (aunque sin schema todavía)
- `.env.local` está en `.gitignore`
- `src/lib/prisma.ts` exporta `prisma` como singleton

### Commits sugeridos
```
git init
git add .
git commit -m "chore: initialize Next.js project with Tailwind and TypeScript"
git commit -m "chore: add Supabase, Prisma and Gemini dependencies"
git commit -m "chore: configure lib/prisma, lib/supabase/client and server"
git commit -m "chore: add .env.example with all required variables"
```

---

## Fase 2 — Schema Prisma y migración

**Objetivo:** Modelo `Pitch` definido en Prisma, migrado a Supabase PostgreSQL.

### Archivos creados/modificados
```
prisma/
├── schema.prisma               ← modelo Pitch con enums Stage y PitchType
└── migrations/
    └── 0001_init/
        └── migration.sql       ← generado por prisma migrate dev
src/
└── types/
    └── pitch.ts                ← re-exporta tipos desde @prisma/client
```

### Schema Prisma completo
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}

model Pitch {
  id          String    @id @default(cuid())
  ownerId     String
  slug        String    @unique
  isPublic    Boolean   @default(false)

  name        String
  tagline     String?
  description String?
  industry    String?
  stage       Stage     @default(IDEA)
  pitchType   PitchType @default(HACKATHON)
  demoLink    String?
  repoLink    String?

  problem               String?
  solution              String?
  targetAudience        String?
  valueProp             String?
  features              String?
  differentiator        String?
  businessModel         String?
  competition           String?
  techStack             String?
  oneMinutePitch        String?
  presentationStructure String?

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum Stage {
  IDEA
  PROTOTYPE
  VALIDATING
  READY
}

enum PitchType {
  HACKATHON
  STARTUP
  ACADEMIC
  DIGITAL_PRODUCT
}
```

### Comandos
```bash
npx prisma migrate dev --name init       # crea la migración y aplica
npx prisma generate                      # genera el cliente
npx prisma studio                        # verificar tabla Pitch en UI
```

### Validaciones de la fase
- `npx prisma migrate dev` termina sin errores
- La tabla `Pitch` aparece en Prisma Studio con todas las columnas
- `npx prisma studio` muestra los enums `Stage` y `PitchType`
- `src/types/pitch.ts` re-exporta `Pitch`, `Stage`, `PitchType` desde `@prisma/client`

### Commits sugeridos
```
git commit -m "feat: add Prisma schema with Pitch model and Stage/PitchType enums"
git commit -m "feat: apply initial database migration to Supabase"
```

---

## Fase 3 — Autenticación con Supabase Auth

**Objetivo:** Registro, login, logout y middleware protegiendo `/dashboard/**`.

### Archivos creados/modificados
```
src/
├── middleware.ts                        ← protege /dashboard/**, redirige a /login
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx                ← formulario login
│   │   └── register/
│   │       └── page.tsx                ← formulario registro
│   └── (dashboard)/
│       └── dashboard/
│           └── page.tsx                ← placeholder protegido
└── lib/
    └── supabase/
        ├── client.ts                   ← createBrowserClient (ya existe)
        ├── server.ts                   ← createServerClient con cookies
        └── middleware.ts               ← helper updateSession
```

### Estrategia Supabase Auth
- `@supabase/ssr` maneja cookies automáticamente en Next.js App Router
- `middleware.ts` llama `updateSession()` en cada request y redirige:
  - `/dashboard/**` sin sesión → `/login`
  - `/login` o `/register` con sesión → `/dashboard`
- Login y registro usan `supabase.auth.signInWithPassword()` y `supabase.auth.signUp()` desde el cliente
- Logout usa `supabase.auth.signOut()` desde un Server Action o route handler
- El `userId` del usuario autenticado se obtiene con `supabase.auth.getUser()` en Server Components

### Archivos clave — responsabilidades
| Archivo | Responsabilidad |
|---|---|
| `middleware.ts` | Interceptar requests, refrescar sesión, redirigir |
| `lib/supabase/server.ts` | `createServerClient` con `cookies()` de Next.js |
| `lib/supabase/client.ts` | `createBrowserClient` para componentes cliente |
| `lib/supabase/middleware.ts` | `updateSession()` helper |
| `app/(auth)/login/page.tsx` | Formulario email + contraseña, errores inline |
| `app/(auth)/register/page.tsx` | Formulario registro, errores inline |

### Validaciones de la fase
- Registrarse con email/contraseña crea usuario en Supabase Auth Dashboard
- Login con credenciales correctas redirige a `/dashboard`
- Login con credenciales incorrectas muestra error inline (sin reload de página)
- Acceder a `/dashboard` sin sesión redirige a `/login`
- Logout elimina la sesión y redirige a `/login`
- La sesión persiste al recargar la página

### Commits sugeridos
```
git commit -m "feat: configure Supabase SSR middleware with session refresh"
git commit -m "feat: add login page with email/password form and inline errors"
git commit -m "feat: add register page with email/password form and inline errors"
git commit -m "feat: protect /dashboard/** routes via middleware redirect"
git commit -m "feat: add logout server action"
```

---

## Fase 4 — Dashboard y CRUD de pitches

**Objetivo:** Dashboard con cards de pitches, crear nuevo pitch, eliminar pitch.

### Archivos creados/modificados
```
src/
├── app/
│   └── (dashboard)/
│       └── dashboard/
│           ├── page.tsx                    ← Server Component: lista pitches del usuario
│           ├── loading.tsx                 ← skeleton cards
│           └── pitches/
│               └── new/
│                   └── page.tsx            ← formulario crear pitch
├── components/
│   ├── dashboard/
│   │   ├── PitchCard.tsx                   ← card con nombre, tagline, etapa, tipo, badge
│   │   ├── PitchCardActions.tsx            ← botones: editar, ver público, eliminar
│   │   ├── EmptyState.tsx                  ← estado vacío con CTA
│   │   └── NewPitchForm.tsx                ← formulario nombre + descripción
└── lib/
    ├── actions/
    │   └── pitch.actions.ts                ← Server Actions: createPitch, deletePitch
    └── utils/
        └── slug.ts                         ← generateSlug(name), ensureUniqueSlug(slug)
```

### Lógica de slug (`lib/utils/slug.ts`)
- `generateSlug(name: string): string` → convierte a kebab-case lowercase, sin caracteres especiales
- `ensureUniqueSlug(slug: string): Promise<string>` → consulta Prisma, si existe agrega `-2`, `-3`, etc.

### Server Actions (`lib/actions/pitch.actions.ts`)
- `createPitch(formData)` → genera slug, llama `ensureUniqueSlug`, inserta en Prisma con `ownerId` del usuario autenticado, redirige a `/dashboard/pitches/[id]`
- `deletePitch(id)` → verifica que `ownerId === userId`, elimina de Prisma, redirige a `/dashboard`

### Validaciones de la fase
- El dashboard muestra una card por cada pitch del usuario autenticado
- Un usuario no ve los pitches de otro usuario
- Crear un pitch redirige al editor con el ID correcto
- El slug se genera automáticamente desde el nombre (ej: "Mi App" → "mi-app")
- Si el slug ya existe, se genera "mi-app-2" automáticamente
- Eliminar un pitch desde la card elimina de la base de datos y refresca el dashboard
- El estado vacío aparece cuando el usuario no tiene pitches

### Commits sugeridos
```
git commit -m "feat: add slug generation utility with uniqueness enforcement"
git commit -m "feat: add createPitch and deletePitch server actions"
git commit -m "feat: add dashboard page with pitch cards and empty state"
git commit -m "feat: add new pitch form at /dashboard/pitches/new"
git commit -m "feat: add PitchCard component with edit, view public and delete actions"
```

---

## Fase 5 — Editor de pitch

**Objetivo:** Editor completo con metadata, 11 secciones, estado de guardado y toggle público/privado.

### Archivos creados/modificados
```
src/
├── app/
│   └── (dashboard)/
│       └── dashboard/
│           └── pitches/
│               └── [id]/
│                   └── page.tsx            ← Server Component: carga pitch, pasa a editor
├── components/
│   └── editor/
│       ├── PitchEditor.tsx                 ← Client Component raíz del editor
│       ├── MetadataPanel.tsx               ← campos metadata + slug + toggle + eliminar
│       ├── SectionField.tsx                ← textarea individual + botón "Mejorar con IA"
│       ├── SaveButton.tsx                  ← botón guardar con 4 estados
│       ├── ProgressIndicator.tsx           ← X/11 secciones completadas
│       └── DeletePitchButton.tsx           ← botón eliminar con confirmación
└── lib/
    └── actions/
        └── pitch.actions.ts                ← agregar: updatePitch, togglePublic, validateSlug
```

### Nuevas Server Actions en `pitch.actions.ts`
- `updatePitch(id, data)` → verifica ownership, actualiza en Prisma, devuelve pitch actualizado
- `togglePublic(id, isPublic)` → actualiza solo `isPublic`, devuelve nuevo estado
- `validateSlug(slug, pitchId)` → verifica unicidad excluyendo el pitch actual, devuelve `{ available: boolean, suggestion?: string }`

### Estados de guardado en `SaveButton.tsx`
- `idle` con cambios pendientes → muestra "Sin guardar" en amarillo
- `saving` → muestra "Guardando..." con spinner
- `saved` → muestra "Guardado ✓" en verde, vuelve a `idle` tras 2s
- `error` → muestra "Error al guardar" en rojo con botón "Reintentar"

### Indicador de progreso (`ProgressIndicator.tsx`)
Cuenta cuántos de estos 11 campos tienen contenido: `problem`, `solution`, `targetAudience`, `valueProp`, `features`, `differentiator`, `businessModel`, `competition`, `techStack`, `oneMinutePitch`, `presentationStructure`.

### Validaciones de la fase
- El editor carga los datos del pitch existente al abrir
- Editar cualquier campo cambia el estado a "Sin guardar"
- Guardar actualiza la base de datos y muestra "Guardado ✓"
- Un usuario no puede editar el pitch de otro (server action verifica ownership)
- El slug muestra error inline si ya está tomado, con sugerencia alternativa
- El toggle público/privado se guarda inmediatamente al cambiar
- El botón eliminar pide confirmación antes de proceder
- El indicador de progreso refleja las secciones con contenido en tiempo real

### Commits sugeridos
```
git commit -m "feat: add pitch editor page at /dashboard/pitches/[id]"
git commit -m "feat: add MetadataPanel with slug validation and public toggle"
git commit -m "feat: add SectionField component with textarea for each section"
git commit -m "feat: add SaveButton with four save states"
git commit -m "feat: add ProgressIndicator showing completed sections"
git commit -m "feat: add updatePitch and togglePublic server actions"
git commit -m "feat: add DeletePitchButton with confirmation dialog"
```

---

## Fase 6 — Integración Gemini + fallback mock

**Objetivo:** 5 acciones de IA funcionando con Gemini y fallback mock diferenciado por tipo de pitch.

### Archivos creados/modificados
```
src/
├── app/
│   └── api/
│       └── ai/
│           ├── generate/route.ts           ← POST: genera pitch inicial completo
│           ├── improve/route.ts            ← POST: mejora una sección
│           ├── review/route.ts             ← POST: revisa pitch completo
│           ├── one-minute/route.ts         ← POST: genera pitch de 1 minuto
│           └── structure/route.ts          ← POST: sugiere estructura de presentación
├── lib/
│   ├── gemini/
│   │   ├── client.ts                       ← inicializa GoogleGenAI, detecta GEMINI_API_KEY
│   │   ├── prompts.ts                      ← todas las funciones de prompt por acción
│   │   └── mock.ts                         ← respuestas mock por PitchType y acción
│   └── types/
│       └── ai.ts                           ← tipos: AIAction, AIRequest, AIResponse
└── components/
    └── editor/
        ├── AIPanel.tsx                     ← panel de feedback de "Revisar pitch"
        ├── AIGenerateButton.tsx            ← botón global "Generar pitch inicial"
        └── SectionField.tsx               ← (modificar) agrega botón "Mejorar con IA"
```

### Estrategia Gemini (`lib/gemini/client.ts`)
```
Si GEMINI_API_KEY está definida → usar GoogleGenAI con modelo "gemini-1.5-flash"
Si no está definida o Gemini lanza error → activar fallback mock automáticamente
```
El cliente exporta una función `callGemini(prompt: string): Promise<string>` que maneja el fallback internamente. Las API routes nunca tratan el mock como error.

### Estrategia de prompts (`lib/gemini/prompts.ts`)
Cada acción tiene su función de prompt que recibe los datos del pitch:
- `buildGeneratePrompt(name, description, pitchType)` → genera las 11 secciones en JSON
- `buildImprovePrompt(sectionKey, currentContent, pitchContext)` → mejora una sección
- `buildReviewPrompt(pitchSections, pitchType)` → devuelve feedback por sección en JSON
- `buildOneMinutePrompt(pitchSections)` → resumen en ~150 palabras
- `buildStructurePrompt(pitchSections, pitchType)` → lista de slides con título y duración

### Estrategia fallback mock (`lib/gemini/mock.ts`)
- `getMockResponse(action: AIAction, pitchType: PitchType): string`
- Cada combinación de `action × pitchType` tiene una respuesta hardcodeada realista
- Ejemplo: `generate × HACKATHON` devuelve un pitch de hackathon completo ficticio pero coherente
- Total: 5 acciones × 4 tipos = 20 respuestas mock distintas

### Contrato de API routes
Todas las routes:
- Verifican sesión activa (401 si no hay sesión)
- Verifican que el pitch pertenece al usuario autenticado (403 si no)
- Reciben `{ pitchId, ...params }` en el body
- Devuelven `{ result: string }` o `{ error: string }`
- Usan `callGemini()` que ya incluye el fallback

### Validaciones de la fase
- "Generar pitch inicial" llena todas las secciones en el editor (sin recargar página)
- "Mejorar esta sección" actualiza solo esa sección en el editor
- "Revisar pitch completo" muestra un panel con feedback estructurado por sección
- "Generar pitch de 1 minuto" llena el campo correspondiente
- "Sugerir estructura de presentación" llena el campo correspondiente
- Con `GEMINI_API_KEY` vacía, todas las acciones funcionan con datos mock coherentes
- Desconectar la API en runtime activa el fallback sin mostrar error al usuario
- Los spinners por botón funcionan correctamente (no bloquean la pantalla)

### Commits sugeridos
```
git commit -m "feat: add Gemini client with automatic mock fallback"
git commit -m "feat: add AI prompt builders for all 5 actions"
git commit -m "feat: add mock responses differentiated by pitch type (4 types × 5 actions)"
git commit -m "feat: add /api/ai/generate route for initial pitch generation"
git commit -m "feat: add /api/ai/improve route for single section improvement"
git commit -m "feat: add /api/ai/review route with structured feedback"
git commit -m "feat: add /api/ai/one-minute and /api/ai/structure routes"
git commit -m "feat: wire AI buttons in editor with loading states"
```

---

## Fase 7 — Vista pública `/p/[slug]`

**Objetivo:** Pitch público accesible sin login, con 404 para slugs inválidos o pitches privados.

### Archivos creados/modificados
```
src/
├── app/
│   └── p/
│       └── [slug]/
│           └── page.tsx                    ← Server Component: carga por slug, verifica isPublic
├── components/
│   └── public/
│       ├── PublicPitchHeader.tsx           ← nombre, tagline, metadata, links
│       ├── PublicPitchSection.tsx          ← sección individual (solo si tiene contenido)
│       └── PublicPitchFooter.tsx           ← "Creado con PitchLab AI"
└── app/
    └── not-found.tsx                       ← página 404 global amigable
```

### Lógica del Server Component `p/[slug]/page.tsx`
1. Busca en Prisma: `prisma.pitch.findUnique({ where: { slug } })`
2. Si no existe → `notFound()` (activa `not-found.tsx`)
3. Si existe pero `isPublic === false` → `notFound()`
4. Si existe y es público → renderiza con `PublicPitchHeader` + secciones con contenido + `PublicPitchFooter`

### Secciones omitidas
`PublicPitchSection` recibe `content: string | null` y retorna `null` si está vacío o es null. Solo se renderizan las secciones con contenido.

### CSS print (`globals.css` o layout de `/p/`)
```css
@media print {
  nav, footer button, .no-print { display: none; }
  body { font-size: 12pt; }
}
```

### Validaciones de la fase
- `/p/mi-app` con pitch público muestra el pitch completo sin navbar de la app
- `/p/mi-app` con pitch privado devuelve página 404 amigable
- `/p/slug-inexistente` devuelve página 404 amigable
- Las secciones vacías no aparecen en la vista pública
- `Ctrl+P` en el navegador genera una vista limpia e imprimible
- El link de la vista pública en el dashboard apunta a la URL correcta

### Commits sugeridos
```
git commit -m "feat: add public pitch view at /p/[slug] for published pitches"
git commit -m "feat: add PublicPitchHeader, PublicPitchSection and PublicPitchFooter components"
git commit -m "feat: return 404 for private or non-existent pitch slugs"
git commit -m "feat: add CSS media print styles for browser PDF export"
git commit -m "feat: add global 404 not-found page"
```

---

## Fase 8 — Landing page y pulido UI

**Objetivo:** Landing page funcional, UI consistente, responsive, lista para demo.

### Archivos creados/modificados
```
src/
├── app/
│   └── page.tsx                            ← landing completa (reemplaza placeholder)
├── components/
│   ├── ui/
│   │   ├── Button.tsx                      ← variantes: primary, secondary, ghost, danger
│   │   ├── Badge.tsx                       ← badge público/privado, etapa, tipo
│   │   ├── Spinner.tsx                     ← spinner reutilizable para loading states
│   │   └── ConfirmDialog.tsx               ← dialog de confirmación para eliminar
│   └── layout/
│       ├── Navbar.tsx                      ← navbar autenticado (dashboard)
│       └── AppShell.tsx                    ← wrapper layout con navbar
```

### Landing page (`app/page.tsx`)
Secciones mínimas para demo:
1. Hero: título, subtítulo, CTA "Empieza gratis" → `/register`
2. Problema: 3 puntos de dolor del usuario (hackathon, estructura, compartir)
3. Solución: 3 features clave (editor estructurado, IA, URL pública)
4. CTA final: "Crea tu primer pitch en minutos"

### Validaciones de la fase
- La landing carga sin errores y tiene CTA funcional a `/register`
- El dashboard es responsive (una columna en mobile, grid en desktop)
- El editor es usable en mobile (una columna, metadata arriba, secciones abajo)
- Los badges de etapa y tipo son visibles y legibles en las cards
- El `ConfirmDialog` aparece antes de eliminar un pitch
- No hay errores de TypeScript en `npm run build`
- No hay errores de consola en el navegador

### Commits sugeridos
```
git commit -m "feat: add landing page with hero, problem and solution sections"
git commit -m "feat: add shared UI components: Button, Badge, Spinner, ConfirmDialog"
git commit -m "feat: add Navbar and AppShell layout components"
git commit -m "style: make dashboard and editor responsive for mobile"
```

---

## Fase 9 — Deploy a Vercel

**Objetivo:** Proyecto desplegado en Vercel, repositorio público en GitHub, URL funcional.

### Pasos

1. **GitHub**
   - Crear repositorio público en GitHub
   - `git remote add origin https://github.com/[user]/pitchlab`
   - `git push -u origin main`

2. **Supabase**
   - Confirmar que las migraciones están aplicadas en el proyecto Supabase productivo
   - Copiar `DATABASE_URL` (pooled), `DIRECT_URL` (direct), `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`

3. **Vercel**
   - Importar repositorio desde Vercel Dashboard
   - Agregar variables de entorno:
     - `DATABASE_URL`
     - `DIRECT_URL`
     - `NEXT_PUBLIC_SUPABASE_URL`
     - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
     - `GEMINI_API_KEY`
   - Deploy inicial

4. **Post-deploy**
   - Verificar que `npx prisma migrate deploy` fue ejecutado (o configurar en build command)
   - Build command en Vercel: `prisma generate && prisma migrate deploy && next build`

### Validaciones de la fase
- El build de Vercel termina sin errores
- La URL de producción carga la landing page
- Registro y login funcionan en producción
- Crear un pitch, editar y guardar funciona en producción
- La vista pública `/p/[slug]` es accesible sin login en producción
- Las acciones de IA (o mock) funcionan en producción
- El repositorio en GitHub es público

### Commits sugeridos
```
git commit -m "chore: add vercel.json with build configuration"
git commit -m "chore: update package.json build script with prisma generate and migrate"
git commit -m "docs: update README with setup instructions and env vars"
```

---

## Resumen de fases

| Fase | Objetivo | Criterio de salida |
|---|---|---|
| 1 — Setup | Proyecto inicializado | `npm run dev` arranca sin errores |
| 2 — Schema | Prisma + migración | Tabla `Pitch` en Supabase |
| 3 — Auth | Login, register, logout | Middleware protege `/dashboard/**` |
| 4 — CRUD | Dashboard + crear + eliminar | Cards con pitches, slug único |
| 5 — Editor | 11 secciones + metadata + guardado | Save states funcionan, ownership verificado |
| 6 — IA | 5 acciones Gemini + mock | Mock funciona sin API key |
| 7 — Vista pública | `/p/[slug]` + 404 | Pitch público accesible sin login |
| 8 — Pulido | Landing + responsive + UI | `npm run build` sin errores |
| 9 — Deploy | Vercel + GitHub | URL de producción funcional |

---

## Arquitectura final de carpetas

```
src/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── (dashboard)/
│   │   └── dashboard/
│   │       ├── page.tsx
│   │       ├── loading.tsx
│   │       └── pitches/
│   │           ├── new/page.tsx
│   │           └── [id]/page.tsx
│   ├── api/
│   │   └── ai/
│   │       ├── generate/route.ts
│   │       ├── improve/route.ts
│   │       ├── review/route.ts
│   │       ├── one-minute/route.ts
│   │       └── structure/route.ts
│   ├── p/
│   │   └── [slug]/page.tsx
│   ├── not-found.tsx
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Badge.tsx
│   │   ├── Spinner.tsx
│   │   └── ConfirmDialog.tsx
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   └── AppShell.tsx
│   ├── dashboard/
│   │   ├── PitchCard.tsx
│   │   ├── PitchCardActions.tsx
│   │   ├── EmptyState.tsx
│   │   └── NewPitchForm.tsx
│   ├── editor/
│   │   ├── PitchEditor.tsx
│   │   ├── MetadataPanel.tsx
│   │   ├── SectionField.tsx
│   │   ├── SaveButton.tsx
│   │   ├── ProgressIndicator.tsx
│   │   ├── DeletePitchButton.tsx
│   │   ├── AIPanel.tsx
│   │   └── AIGenerateButton.tsx
│   └── public/
│       ├── PublicPitchHeader.tsx
│       ├── PublicPitchSection.tsx
│       └── PublicPitchFooter.tsx
├── lib/
│   ├── prisma.ts
│   ├── supabase/
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── middleware.ts
│   ├── actions/
│   │   └── pitch.actions.ts
│   ├── gemini/
│   │   ├── client.ts
│   │   ├── prompts.ts
│   │   └── mock.ts
│   ├── utils/
│   │   └── slug.ts
│   └── types/
│       ├── pitch.ts
│       └── ai.ts
└── middleware.ts
```
