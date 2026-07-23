---
name: create-component
description: Crea un componente de React siguiendo la arquitectura, las convenciones de TypeScript, estilos y contenido definidas para este proyecto.
---

# Crear componente

Creá el componente de React solicitado respetando las convenciones definidas para este proyecto.

## 1. Determinar la ubicación

Ubicá el componente en el directorio más apropiado:

- `src/components/layout`: componentes estructurales del sitio como `Header`, `Footer` o `Navigation`.
- `src/components/sections`: secciones principales de una página como `Hero`, `Synopsis`, `Gallery` o `Credits`.
- `src/components/shared`: componentes reutilizables utilizados en distintas partes del sitio.

No crees una nueva categoría de componentes si la estructura actual es suficiente.

---

## 2. Estructura del componente

Para componentes que tengan estilos propios, utilizá la siguiente estructura:

```text
ComponentName/
├── ComponentName.tsx
├── ComponentName.module.css
└── index.ts
```

Si se trata de un componente muy pequeño que no necesita estilos específicos, es aceptable utilizar únicamente un archivo `.tsx`.

No crees archivos vacíos ni archivos que todavía no sean necesarios.

---

## 3. Convenciones de nombres

Utilizá:

- `PascalCase` para nombres de componentes.
- `PascalCase` para carpetas de componentes y archivos `.tsx`.
- `camelCase` para funciones y variables.
- Nombres descriptivos basados en la responsabilidad del componente y no en su apariencia.

Ejemplos:

```text
HeroSection
FilmSynopsis
NavigationMenu
GalleryImage
```

Evitá nombres genéricos como:

```text
Box
Wrapper
Item
Component
```

salvo que su propósito sea completamente evidente dentro del contexto.

---

## 4. TypeScript

Utilizá TypeScript en todos los componentes.

Definí siempre las propiedades (`props`) de forma explícita cuando el componente reciba información.

Ejemplo:

```tsx
type FilmSynopsisProps = {
  title: string;
  description: string;
};

export function FilmSynopsis({
  title,
  description,
}: FilmSynopsisProps) {
  return (
    <section>
      <h2>{title}</h2>
      <p>{description}</p>
    </section>
  );
}
```

No utilices `any`.

Preferí definir los tipos junto al componente. Movelos a `src/types` únicamente cuando sean compartidos por varias partes de la aplicación.

---

## 5. Server Components y Client Components

Por defecto, todos los componentes deben ser **Server Components**.

Agregá `"use client"` únicamente cuando el componente necesite alguna de las siguientes características:

- Estado de React (`useState`).
- Hooks de efecto (`useEffect`).
- Manejadores de eventos.
- APIs del navegador.
- Librerías que solo funcionen del lado del cliente.
- Contextos cuyo estado dependa del cliente.

No conviertas un componente en Client Component de forma preventiva.

Mantené el límite entre componentes de servidor y cliente lo más pequeño posible.

---

## 6. Estilos

Utilizá **Tailwind CSS** para:

- Layout.
- Espaciados.
- Diseño responsive.
- Alineación.
- Tipografía sencilla.
- Estados simples y clases utilitarias.

Utilizá **CSS Modules** para:

- Animaciones.
- Keyframes.
- Pseudo-elementos.
- Selectores complejos.
- Máscaras y efectos visuales.
- Estilos específicos del componente.
- Combinaciones largas o difíciles de leer de clases de Tailwind.

Cuando sea necesario utilizar ambos, combinarlos de forma clara.

Ejemplo:

```tsx
import styles from './HeroSection.module.css';

export function HeroSection() {
  return (
    <section className={`${styles.hero} relative min-h-screen`}>
      {/* contenido */}
    </section>
  );
}
```

Evitá `className` excesivamente largos.

No utilices estilos inline salvo que el valor deba calcularse dinámicamente.

---

## 7. Contenido

No escribas contenido del proyecto directamente dentro de los componentes cuando corresponda almacenarlo en `src/content`.

Preferí:

```tsx
<FilmSynopsis
  title={filmContent.synopsis.title}
  description={filmContent.synopsis.description}
/>
```

en lugar de escribir el texto del cortometraje directamente dentro del componente.

Los componentes deben permanecer independientes del origen del contenido para facilitar una futura integración con un CMS.

---

## 8. Imports

Utilizá el alias configurado (`@/*`) para importar archivos fuera del directorio actual del componente.

Ejemplo:

```tsx
import { filmContent } from '@/content/film';
```

Utilizá imports relativos únicamente para archivos del mismo componente.

Ejemplo:

```tsx
import styles from './HeroSection.module.css';
```

Mantené los imports ordenados y eliminá aquellos que no se utilicen.

---

## 9. Accesibilidad

Utilizá HTML semántico siempre que sea posible:

- `header`
- `nav`
- `main`
- `section`
- `article`
- `footer`

Respetá la jerarquía correcta de encabezados (`h1`, `h2`, etc.).

Todas las imágenes relevantes deben tener un texto alternativo (`alt`) descriptivo.

Los elementos interactivos deben utilizar componentes nativos como `button` o `a`.

No utilices un `div` clickeable cuando exista un elemento HTML semánticamente apropiado.

---

## 10. Dependencias

No instales nuevas dependencias salvo que el usuario lo solicite explícitamente o que las herramientas actuales no permitan resolver correctamente el problema.

Antes de proponer una dependencia nueva, explicá:

- Qué problema resuelve.
- Por qué las herramientas actuales no son suficientes.
- Qué impacto tendrá en el mantenimiento del proyecto.

---

## 11. Validación

Una vez creado o modificado el componente:

1. Formateá los archivos afectados.
2. Ejecutá ESLint sobre el código modificado.
3. Verificá que TypeScript no reporte errores.
4. Informá qué archivos fueron creados o modificados.
5. Indicá cualquier decisión o supuesto que deba ser validado.

No realices commits, push, creación de Pull Requests ni instales dependencias salvo que el usuario lo solicite explícitamente.

---

## Idioma

Toda la documentación del proyecto, las skills y las respuestas de Claude deberán escribirse en español.

Utilizá voseo (Argentina/Uruguay) para mantener un tono natural y consistente entre toda la documentación técnica.

Los identificadores del código (variables, funciones, componentes, archivos, etc.) deberán mantenerse en inglés siguiendo las convenciones habituales del ecosistema JavaScript y React.

Los comentarios en el código deberán escribirse en español únicamente cuando aporten contexto que no sea evidente leyendo el código.