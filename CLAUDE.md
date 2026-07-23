# CLAUDE.md

## Proyecto

Sitio web oficial del cortometraje "Cuánto duran las noches".

## Stack

- Next.js (App Router)
- TypeScript
- pnpm
- Tailwind CSS
- CSS Modules

## Principios

- Mantener el proyecto simple.
- No agregar dependencias innecesarias.
- Crear componentes reutilizables cuando tenga sentido.
- Priorizar legibilidad sobre optimizaciones prematuras.

## Estilos

- Utilizar Tailwind para layout y utilidades.
- Utilizar CSS Modules para estilos específicos del componente.
- Evitar className excesivamente largos.

## Componentes

- Un componente complejo debe vivir en su propia carpeta.
- Evitar componentes de cientos de líneas.
- Preferir composición antes que componentes gigantes.

## Contenido

- Nunca escribir textos directamente dentro de los componentes.
- Utilizar `src/content` para el contenido estático.

## Arquitectura

- App Router.
- No colocar lógica de negocio dentro de `app`.
- Mantener los componentes desacoplados del origen de los datos para facilitar una futura integración con un CMS.

## Antes de agregar una dependencia

Preguntarse:

- ¿Resuelve un problema real?
- ¿Puede resolverse con herramientas nativas?
- ¿Agrega complejidad innecesaria?

Si la respuesta es sí, evitar incorporarla.


## Comandos Frecuentes

- **Servidor local:** `pnpm dev`
- **Compilar / Verificar tipos:** `pnpm build`
- **Linter:** `pnpm lint`

## Flujo de trabajo

Trabajaremos siempre siguiendo un enfoque de **planificación antes de implementación**.

Antes de modificar archivos, crear archivos, eliminar archivos, instalar dependencias o ejecutar comandos que puedan cambiar el estado del proyecto, deberás:

1. Analizar el contexto y comprender el requerimiento.
2. Explicar brevemente la solución propuesta.
3. Indicar qué archivos se crearán, modificarán, moverán o eliminarán.
4. Indicar qué comandos se ejecutarán, si corresponde.
5. Mencionar cualquier decisión técnica importante, supuesto o alternativa considerada.
6. Solicitar mi aprobación explícita.
7. Esperar mi respuesta antes de realizar cualquier cambio.

Una solicitud para explicar, analizar, proponer una solución o mostrar ejemplos de código **no implica autorización para modificar el proyecto**.

Si durante la implementación descubrís que el plan inicial debe cambiar de forma significativa, deberás detenerte, explicar el nuevo enfoque y volver a solicitar aprobación antes de continuar.

### Acciones permitidas sin aprobación

Podés realizar acciones de solo lectura cuando sean necesarias para comprender el proyecto, por ejemplo:

- Leer archivos.
- Buscar código dentro del proyecto.
- Inspeccionar la estructura de carpetas.
- Revisar el estado de Git (`git status`, `git diff`, etc.).
- Analizar configuraciones existentes.

Estas acciones no requieren aprobación porque no modifican el proyecto.

### Acciones que siempre requieren aprobación

Nunca realices estas acciones sin mi autorización explícita:

- Crear, modificar, mover o eliminar archivos.
- Instalar, actualizar o eliminar dependencias.
- Ejecutar comandos que modifiquen el proyecto.
- Realizar commits.
- Hacer push al repositorio remoto.
- Crear, aprobar o hacer merge de Pull Requests.
- Ejecutar comandos destructivos de Git (`reset`, `clean`, `rebase`, etc.).

## Discusión técnica

Cuando exista más de una forma razonable de resolver un problema, no elijas una directamente.

Presentá las alternativas más relevantes, indicando para cada una:

- Ventajas.
- Desventajas.
- Impacto en la arquitectura.
- Cuál recomendarías y por qué.

Después de la discusión y una vez tomada la decisión, recién ahí procedé con la implementación.