# Contexto Unificado del Proyecto ArabicaGc (MVP: 15 de Julio)

Este documento consolida toda la información relevante sobre el proyecto ArabicaGc, su arquitectura técnica, las prioridades del Producto Mínimo Viable (MVP) y las decisiones detalladas sobre el esquema de la base de datos. Sirve como la fuente principal de verdad para el equipo de desarrollo y para asegurar la persistencia del contexto.

---

## 1. Descripción General del Proyecto

- **Nombre:** ArabicaGc
- **Propósito:** Es una plataforma digital que conecta productores de café con compradores y laboratorios de calidad, optimizando la trazabilidad y la comercialización del café.
- **Flujo Principal:** El sistema permite a los productores postular lotes de café, enviarlos a laboratorios para su evaluación y, tras la aprobación, ponerlos a disposición de los compradores en la plataforma.

---

## 2. Contexto Técnico y Decisiones Clave

- **Frontend Actual (Productor/Comprador):** El dashboard existente (`apps/arabica-old`) está construido en **Nuxt.js**. Inicialmente estático, necesita ser adaptado para funcionar con Server-Side Rendering (SSR) y desplegarse en Vercel para el MVP.
- **Backend (Migración):** Se ha tomado la decisión estratégica de migrar directamente desde **Cockpit CMS** a una **API REST en Next.js** (`apps/api`). La gestión de la base de datos se realizará con **Supabase** (PostgreSQL) y **Prisma** como ORM. Esta decisión elimina la dependencia de Cockpit CMS y los riesgos de migración post-MVP, asegurando la integridad y escalabilidad desde el inicio.
- **Autenticación:** La autenticación se implementará con **NextAuth.js** en el frontend. El backend solo validará los tokens JWT con un secreto compartido para proteger las rutas.
- **Dashboards Adicionales:** El dashboard del laboratorio (`apps/laboratorio`) y el panel administrativo (`arabicagc-dashboard`) se desarrollarán en **Next.js**.
- **Estructura del Monorepo:** El proyecto es un monorepo gestionado con **Turborepo**. El código compartido reside en la carpeta `packages/` y las aplicaciones en `apps/`.
- **Convenciones Generales:** Se utilizará **TypeScript estricto**, preferentemente **React Server Components**, estilos con **Tailwind CSS v4** (configuración con `@theme` en CSS), validaciones con **Zod** y documentación de API con **OpenAPI**.
- **Centralización de Prisma:** El esquema de Prisma (`schema.prisma`) y el cliente de Prisma se centralizarán en la carpeta raíz `packages/prisma` para una gestión coherente.

---

## 3. Alcance y Prioridades del MVP (Fecha Límite: 15 de Julio)

El objetivo principal es entregar un Producto Mínimo Viable (MVP) que sea funcional y estable, completando el ciclo Productor → Laboratorio → Comprador.

- **Estrategia Crucial:** La estrategia prioritaria es comenzar migrando el backend de Cockpit a la API de Next.js (con Supabase y Prisma) desde el inicio. Esto asegura la integridad de los datos y la escalabilidad futura, evitando doble trabajo y riesgos de migración a última hora.

- **Orden Óptimo de Ejecución (para un solo programador):**

  1.  **Backend y Base de Datos:** Configuración inicial de Supabase/PostgreSQL y definición completa del esquema de Prisma.
  2.  **Endpoints REST y Protección JWT:** Implementación de los endpoints API necesarios y aseguramiento de las peticiones.
  3.  **Adaptación de Nuxt.js (SSR) y Conexión a la Nueva API:** Ajustes del dashboard de Nuxt.js para SSR en Vercel y reemplazo de llamadas a Cockpit por los nuevos endpoints.
  4.  **Dashboard de Laboratorio (Next.js):** Creación de las vistas mínimas para la recepción, evaluación y aprobación de lotes.
  5.  **Panel Administrativo y Pruebas Finales:** Funcionalidades administrativas básicas y pruebas de extremo a extremo del flujo completo (a considerar después del MVP, pero las pruebas del flujo principal son obligatorias).
  6.  **Documentación y Entrega:** Preparación para la presentación del MVP el 15 de julio.

- **Enfoque del MVP:** Priorizar la funcionalidad sobre la perfección visual. Documentar los flujos y endpoints clave. Asegurar que el ciclo principal esté cerrado, aunque sea con lo mínimo indispensable.

---

## 4. Detalles del Modelo de Base de Datos (Prisma Schema)

La base de datos replicará la estructura de Cockpit, incluyendo todos los campos posibles y usando `Enum`s para los campos `select`.

- **Filosofía General:**

  - Se incluirán todos los campos de las colecciones de Cockpit en los modelos de Prisma. Los campos que no eran `required` en Cockpit serán opcionales (`?`) en Prisma.
  - Se crearán `Enum`s para todos los campos de tipo `select` encontrados en los archivos `.model.php` de Cockpit.
  - Los nombres de modelos existentes (ej. `LoteLike`) se mantendrán para facilitar la transición.

- **Decisiones Específicas por Modelo:**

  - **`User` Model:**

    - Se actualizará para incluir todos los campos de `usuarios.model.php` (ej. `nombre`, `apellido`, `picture`, `verificado`, `perfilCompleto`, `perfilBase`), junto con los campos existentes de NextAuth.js (`email`, `emailVerified`, `image`).
    - El campo `tipoLogin` será de tipo `String[]`.
    - El campo `name` (de NextAuth) se mantendrá, y su valor se derivará de `nombre` y `apellido` en la lógica de la aplicación.

  - **NextAuth.js Models (`Account`, `Session`, `VerificationToken`):**

    - Se mantendrán tal como están y se vincularán correctamente al modelo `User`.

  - **Profile Models (`ProducerProfile`, `BuyerProfile`):**

    - Se actualizarán para incluir _todos_ los campos de sus respectivos archivos `.model.php`.
    - Todos los campos `select` de Cockpit se convertirán en `Enum`s dedicados (ej. `ProducerOriginEnum`, `LoteVariedadEnum`, `LoteProcesoEnum`, `LotePerfilEnum`, etc.).
    - **Normalización de Campos "Set" (`direccion`, `numeroTelefonico`):**
      - Estos se normalizarán en modelos Prisma separados: `Address` y `PhoneNumber`.
      - El modelo `Address` contendrá campos como `line1`, `line2`, `city`, `department`, `province`, `district`, `postalCode`.
      - El modelo `PhoneNumber` contendrá `number`, `countryCode`. El campo `bandera` _no_ será migrado.
      - `ProducerProfile`, `BuyerProfile` y el nuevo `LaboratoryProfile` tendrán relaciones a `Address` y `PhoneNumber` en lugar de campos individuales.
      - **Obligatoriedad:** Las relaciones para `ProducerProfile` y `LaboratoryProfile` serán **obligatorias**. Para `BuyerProfile`, las relaciones serán **opcionales**.

  - **`LaboratoryProfile` Model (Nuevo):**

    - Se creará un nuevo modelo, similar en estructura a `BuyerProfile` y `ProducerProfile`.
    - Incluirá campos como `nombre`, `contactoNombre`, `contactoEmail`, y relaciones a `User`, `Address`, `PhoneNumber`, y `Evaluacion`.

  - **`Lote` Model:**

    - Incluirá todos los campos de `lotes.model.php`.
    - Se añadirá un nuevo campo `status` de tipo `LoteStatus` (Enum) para representar el ciclo de vida del lote (ej. `DRAFT`, `PENDING_EVALUATION`, `AVAILABLE`).
    - El campo `perfil` se convertirá a `LotePerfilEnum`.
    - Todos los demás campos `select` de `lotes.model.php` se convertirán a `Enum`s específicos.
    - Tendrá una relación con `Evaluacion`.

  - **`Evaluacion` Model (Nuevo):**

    - Se creará un nuevo modelo con los siguientes campos: `id`, `laboratorioId` (FK a `LaboratoryProfile`), `loteId` (FK a `Lote`, será único), `puntajeFinal`, `notas`, `fechaEvaluacion`.
    - Tendrá un campo `status` de tipo `EvaluacionStatus` (Enum) para rastrear el proceso de evaluación (ej. `PENDING`, `IN_PROGRESS`, `COMPLETED`).
    - También tendrá un campo `isApproved` (Boolean) para indicar el resultado final.

  - **`Favoritos` Model:**

    - El modelo existente `LoteLike` se mantendrá, con `@@map("favoritos")` para el mapeo a la tabla.

  - **`codigoPais` Model:**
    - **Decisión Confirmada:** Este modelo **no** será migrado a Prisma. Los datos relacionados con códigos de país se manejarán a través de listas estáticas o APIs externas en el frontend. (Confirmado que ya no está presente en el esquema `schema.prisma`).

---

## 5. Gestión del Contexto y Documentación

- **Fuente de Verdad:** Este archivo (`docs/contexto/contexto-mvp-consolidado.md`) será la fuente de verdad principal para el contexto del proyecto y las decisiones clave.
- **Cuándo Referenciar y Actualizar:**
  - Al tomar decisiones técnicas importantes (cambios de stack, arquitectura, roadmap).
  - Al incorporar nuevos miembros al equipo.
  - Al preparar entregas, demos o revisiones importantes.
  - Siempre que se cierre la sesión o se reinicie el asistente digital, para recuperar el contexto.
- **Recordatorios:** Se recomienda implementar un recordatorio periódico (cada día o cada dos días al iniciar la jornada) para revisar y actualizar este documento. Esto puede hacerse mediante una nota explícita en el `README` principal del repositorio, un workflow de GitHub Actions, un script local en la terminal, o un recordatorio en un calendario personal.
