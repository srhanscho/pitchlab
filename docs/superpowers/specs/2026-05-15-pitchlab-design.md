# PitchLab AI — Spec de diseño MVP

**Fecha:** 2026-05-15
**Estado:** Aprobado
**Stack:** Next.js App Router · React · TypeScript · Tailwind CSS · Prisma · Supabase PostgreSQL · Supabase Auth · Gemini API (`@google/genai`) · Vercel

---

## 1. Problema que resuelve

Crear un pitch convincente para un hackathon, demo day o entrega académica es difícil y lleva tiempo. Los participantes saben qué construyeron, pero no saben cómo comunicarlo. Los problemas concretos son:

- No hay estructura estándar: cada persona improvisa el orden y las secciones
- El pitch queda incompleto: falta diferenciador, modelo de sostenibilidad o definición del público
- No hay feedback antes de presentar: los vacíos se descubren en vivo
- Compartir el pitch es torpe: Google Doc suelto, PDF por correo, sin link directo
- Cada evento requiere formato distinto (1 min, 3 min, escrito, visual) y el usuario reescribe desde cero

**PitchLab AI resuelve esto** dando estructura predefinida, asistencia activa de IA para llenar y mejorar cada sección, y una URL pública lista para compartir con jueces en segundos.

---

## 2. Usuario objetivo

**Primario:** Estudiante universitario que participa en hackathons, competencias de innovación o entregas de proyectos. No es experto en negocios ni en comunicación. Tiene la idea clara, pero no el pitch. Este usuario define el diseño del MVP.

**Secundario:** Emprendedor temprano (pre-seed, idea stage) que necesita preparar un pitch para demo day o aceleradora. Contexto válido, pero no domina las decisiones del MVP.

**No es usuario objetivo:** Startups con equipo de comunicación, fundadores con experiencia en fundraising, usuarios que necesitan slides con animaciones.

---

## 3. Funcionalidades MVP

### Autenticación
- Registro e inicio de sesión con email/contraseña vía Supabase Auth
- Sesión persistente con middleware de Next.js protegiendo rutas privadas
- Logout

### Dashboard `/dashboard`
- Grid de cards con los pitches del usuario autenticado
- Cada card muestra: nombre, tagline, etapa, tipo de pitch, badge público/privado
- Acciones por card: abrir editor, ver vista pública (si está publicado), eliminar
- Botón "Nuevo pitch" lleva a `/dashboard/pitches/new`
- Estado vacío amigable cuando no hay pitches

### Crear pitch `/dashboard/pitches/new`
- Página (no modal) con campos: nombre del proyecto y descripción corta
- Al enviar, crea el pitch y redirige al editor

### Editor `/dashboard/pitches/[id]`
**Metadata del pitch:**
- Nombre del proyecto
- Tagline
- Descripción corta
- Industria/categoría
- Etapa: `idea` | `prototipo` | `validando` | `listo`
- Tipo de pitch: `hackathon` | `startup` | `académico` | `producto_digital`
- Link demo (opcional)
- Repo (opcional)
- Slug público (auto-generado desde el nombre, editable, único a nivel global)
- Estado público/privado (toggle)

**11 secciones fijas** (cada una con textarea individual):
1. Problema
2. Solución
3. Público objetivo
4. Propuesta de valor
5. Funcionalidades principales
6. Diferenciador
7. Modelo de negocio / sostenibilidad
8. Competencia / alternativas
9. Stack tecnológico
10. Pitch de 1 minuto
11. Estructura de presentación

**Guardado explícito** con botón "Guardar" y 4 estados visibles:
- `Sin guardar` — hay cambios pendientes
- `Guardando...` — request en curso
- `Guardado` — guardado exitoso
- `Error al guardar` — fallo con opción de reintentar

**Indicador de progreso:** cuántas de las 11 secciones tienen contenido.

**Integrado en el editor** (sin página settings separada):
- Edición del slug con validación de unicidad
- Toggle público/privado
- Eliminar pitch (zona de peligro con confirmación)

### Asistente IA — 5 acciones

Todas las acciones tienen loading state por botón (spinner individual, no bloquea la pantalla).

| Acción | Trigger | Comportamiento |
|---|---|---|
| **Generar pitch inicial** | Botón global en el editor | Gemini recibe nombre + descripción corta y genera todas las secciones de una vez como punto de partida |
| **Mejorar esta sección** | Botón junto a cada sección | Gemini reescribe ese campo manteniendo el contexto de nombre, tipo de pitch y descripción |
| **Generar pitch de 1 minuto** | Botón en la sección "Pitch de 1 minuto" | Gemini resume el pitch completo en ~150 palabras para presentación oral |
| **Revisar pitch completo** | Botón global en el editor | Gemini analiza todas las secciones y devuelve feedback estructurado: qué falta, qué es débil, qué está bien. Se muestra en panel dentro del editor. |
| **Sugerir estructura de presentación** | Botón en la sección "Estructura de presentación" | Gemini genera slides sugeridos con título y tiempo estimado por slide |

**Fallback mock (obligatorio):**
- Se activa si `GEMINI_API_KEY` no está definida o si Gemini retorna error
- Las respuestas mock son realistas y diferenciadas por `tipo de pitch` (`hackathon`, `startup`, `académico`, `producto_digital`)
- No son strings genéricos: cada mock tiene contenido coherente con el tipo de proyecto
- El fallback no debe ser visible como "error" en la demo; debe funcionar como respuesta normal

### Vista pública `/p/[slug]`
- Accesible sin login
- Solo visible si el pitch tiene estado público; si es privado o no existe → 404 amigable
- Muestra metadata + secciones con contenido (omite secciones vacías)
- Layout limpio: header con nombre, tagline y metadata visible (industria, etapa, tipo, links), secciones con contenido, footer "Creado con PitchLab AI"
- Sin navbar de la app
- CSS `@media print` para guardar como PDF desde el navegador (sin librería externa)

### Toggle público/privado
- Disponible en el editor
- Cambio guardado inmediatamente en base de datos al activar
- Disponible también en cards del dashboard si no complica la implementación; si complica, solo en el editor

---

## 4. Funcionalidades fuera de alcance (MVP)

| Funcionalidad | Razón |
|---|---|
| Colaboración en tiempo real | Requiere WebSockets o CRDTs |
| Chat con IA / memoria conversacional | Complejidad de UX y backend |
| Exportar PDF con librería (Puppeteer, react-pdf) | Complejidad de deploy en Vercel |
| Contador de visitas en pitches públicos | Tabla adicional y lógica de analytics |
| Filtros y búsqueda en dashboard | No necesario con pocos pitches en demo |
| Kanban por etapa | Valor marginal vs complejidad |
| Secciones flexibles / editor tipo Notion | Rompe modelo de datos fijo y la integración IA |
| OAuth (Google, GitHub) | Email/contraseña suficiente para demo |
| Múltiples workspaces o equipos | Fuera del alcance individual |
| Notificaciones | Sin caso de uso en MVP |
| Historial de versiones del pitch | Complejidad de datos |
| Tabla `User` propia en Prisma | No necesaria en MVP; se usa `userId` de Supabase directamente |
| Acordeones en mobile para secciones | Nice-to-have; puede quedar como mejora de responsive posterior |
| Settings del pitch en página separada | Todo integrado en el editor |

---

## 5. Flujo principal del usuario

```
[Landing /]
    │
    ▼
[Auth /login o /register]
    │  (sesión iniciada)
    ▼
[Dashboard /dashboard]
    │  (clic "Nuevo pitch")
    ▼
[Crear pitch /dashboard/pitches/new]
    │  (nombre + descripción → clic "Crear")
    ▼
[Editor /dashboard/pitches/[id]]
    │
    ├─ Opción A: clic "Generar pitch inicial"
    │       → Gemini (o mock) llena todas las secciones
    │       → usuario revisa y edita
    │
    ├─ Opción B: llenar secciones manualmente
    │       → clic "Mejorar esta sección" por cada una
    │
    ├─ Clic "Revisar pitch completo"
    │       → feedback estructurado en panel lateral
    │
    ├─ Clic "Guardar" → estado "Guardado"
    │
    └─ Activar toggle "Publicar"
            │
            ▼
    [Vista pública /p/[slug]]
            └─ Copiar URL → compartir con jueces / profesores
```

**Flujo del juez (sin login):**
```
Recibe link /p/[slug] → lee el pitch → no necesita cuenta
```

---

## 6. Pantallas necesarias

| Ruta | Pantalla | Descripción |
|---|---|---|
| `/` | Landing | Propósito del producto, CTA "Empieza gratis" → `/register` |
| `/register` | Registro | Formulario email + contraseña, link a login |
| `/login` | Login | Formulario email + contraseña, link a registro, manejo de errores inline |
| `/dashboard` | Dashboard | Grid de cards de pitches, botón "Nuevo pitch", estado vacío |
| `/dashboard/pitches/new` | Crear pitch | Página con nombre y descripción corta |
| `/dashboard/pitches/[id]` | Editor | Metadata + 11 secciones + 5 acciones IA + estado de guardado + toggle publicar |
| `/p/[slug]` | Vista pública | Lectura del pitch sin login, omite secciones vacías, CSS print |
| `404` | No encontrado | Pitch privado, slug inexistente, ruta inválida |

---

## 7. Riesgos técnicos

### R1 — Gemini API en tiempo de demo (severidad: alta)
La API puede fallar o tener rate limiting durante la presentación.
**Mitigación:** fallback mock obligatorio, activado por variable de entorno o error en runtime. Las respuestas mock son realistas y diferenciadas por tipo de pitch.

### R2 — Slugs duplicados (severidad: media)
Dos pitches con el mismo nombre generan el mismo slug.
**Mitigación:** validación de unicidad en el servidor antes de guardar. Si el slug ya existe, sugerir automáticamente `mi-app-2`, `mi-app-3`, etc. El slug es único a nivel global.

### R3 — Supabase Auth + Prisma (severidad: media)
Decisión incorrecta sobre el modelo de usuario genera refactoring costoso.
**Decisión tomada:** usar `userId` de Supabase directamente como `ownerId` en la tabla `pitches`. Sin tabla `User` propia en Prisma para el MVP.

### R4 — Editor denso en mobile (severidad: media)
11 secciones + metadata + botones de IA pueden ser abrumadores en pantallas pequeñas.
**Mitigación:** layout responsive con una sola columna en mobile. Acordeones son una mejora posterior, no un requisito del MVP.

### R5 — Variables de entorno en Vercel (severidad: baja)
Si falta alguna variable, el deploy falla silenciosamente.
**Mitigación:** documentar todas las variables en `.env.example` desde el inicio. Variables requeridas: `DATABASE_URL`, `DIRECT_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `GEMINI_API_KEY`. (`SUPABASE_SERVICE_ROLE_KEY` opcional — solo si se necesitan operaciones admin que bypass RLS; las queries van por Prisma.)

### R6 — Prisma migrate con PgBouncer en Supabase (severidad: baja)
`prisma migrate deploy` puede fallar con la connection string pooled.
**Mitigación:** usar `DIRECT_URL` (sin pooling) para migraciones y `DATABASE_URL` (pooled) para queries en runtime. Configurar ambas desde el inicio.

---

## 8. Criterios de éxito (definición de terminado)

El MVP está terminado cuando todos estos criterios se cumplen:

- [ ] Un usuario puede registrarse, iniciar sesión y cerrar sesión
- [ ] Un usuario puede crear un pitch con metadata completa en `/dashboard/pitches/new`
- [ ] El editor muestra las 11 secciones y guarda correctamente con estado visible (4 estados)
- [ ] El botón "Generar pitch inicial" llena las secciones con Gemini (o mock si no hay API key)
- [ ] El botón "Mejorar esta sección" funciona en al menos una sección
- [ ] El botón "Revisar pitch completo" devuelve feedback estructurado visible en pantalla
- [ ] El botón "Generar pitch de 1 minuto" llena esa sección
- [ ] El botón "Sugerir estructura de presentación" llena esa sección
- [ ] El fallback mock se activa correctamente cuando Gemini falla, con respuestas diferenciadas por tipo de pitch
- [ ] El toggle público/privado cambia el estado y se guarda
- [ ] El pitch publicado es accesible en `/p/[slug]` sin login
- [ ] El pitch privado devuelve 404 en `/p/[slug]`
- [ ] El slug es único: el sistema rechaza o sugiere alternativa si ya existe
- [ ] El dashboard muestra los pitches del usuario con sus estados
- [ ] Se puede eliminar un pitch desde el dashboard o el editor (con confirmación)
- [ ] El proyecto está desplegado y funcional en Vercel
- [ ] El repositorio es público en GitHub

**Definición de "valor real de IA" para la materia:**
La IA tiene valor real si: (a) genera contenido que el usuario no tendría sin ella, (b) el feedback de revisión señala vacíos específicos por sección con sugerencias concretas, y (c) el fallback mock demuestra la intención incluso sin API key activa.

---

## Modelo de datos (referencia para implementación)

```prisma
model Pitch {
  id          String   @id @default(cuid())
  ownerId     String                        // userId de Supabase Auth
  slug        String   @unique
  isPublic    Boolean  @default(false)

  // Metadata
  name        String
  tagline     String?
  description String?
  industry    String?
  stage       Stage    @default(IDEA)
  pitchType   PitchType @default(HACKATHON)
  demoLink    String?
  repoLink    String?

  // Secciones fijas
  problem          String?
  solution         String?
  targetAudience   String?
  valueProp        String?
  features         String?
  differentiator   String?
  businessModel    String?
  competition      String?
  techStack        String?
  oneMinutePitch   String?
  presentationStructure String?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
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

---

## Mejoras futuras (post-MVP)

- Contador de visitas en pitches públicos
- Exportar a PDF con librería (react-pdf o Puppeteer)
- Filtros y búsqueda en dashboard
- Vista kanban por etapa
- OAuth (Google, GitHub)
- Acordeones en mobile para secciones del editor
- Historial de versiones del pitch
- Colaboración (invitar a un co-founder a editar)
- Analytics básico (vistas, tiempo en página)
