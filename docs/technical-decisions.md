# Decisiones técnicas

Este documento registra las principales decisiones técnicas del proyecto **Cuánto duran las noches**.

La intención es mantener una referencia breve y actualizada sobre las tecnologías, versiones y criterios utilizados durante el desarrollo.

## Stack principal

| Categoría                   | Decisión                                                 |
| --------------------------- | -------------------------------------------------------- |
| Framework                   | Next.js                                                  |
| Versión de Next.js          | Última versión estable disponible al iniciar el proyecto |
| Lenguaje                    | TypeScript                                               |
| Configuración de TypeScript | Modo estricto (`strict: true`)                           |
| Node.js                     | Última versión LTS compatible con Next.js                |
| Gestor de paquetes          | pnpm                                                     |
| Sistema de rutas            | App Router                                               |

Las versiones concretas utilizadas por el proyecto deberán quedar fijadas en los archivos correspondientes:

package.json
pnpm-lock.yaml
.nvmrc

## Interfaz y estilos

El proyecto no utilizará inicialmente una librería externa de componentes.

Los componentes visuales se desarrollarán desde cero para mantener control completo sobre la identidad gráfica del cortometraje.

Se utilizarán:

* Tailwind CSS para layouts, espaciados, responsive y estilos utilitarios.
* CSS Modules para animaciones, efectos visuales, pseudo-elementos y estilos complejos o específicos de un componente.

Se intentará evitar que los componentes acumulen listas excesivamente largas de clases utilitarias.

## Arquitectura

El proyecto utilizará el App Router de Next.js.

La página principal estará planteada inicialmente como una single page compuesta por diferentes secciones.

La arquitectura deberá permitir agregar páginas independientes en el futuro sin modificar la base del proyecto.

Ejemplo:

  src/
  ├── app/
  │   ├── layout.tsx
  │   ├── page.tsx
  │   └── otras-rutas/
  ├── components/
  ├── content/
  ├── styles/
  └── types/

## Calidad del código

Para mantener un estilo consistente entre todos los colaboradores, el proyecto utilizará:

- ESLint para el análisis estático del código.
- Prettier para el formateo automático.
- EditorConfig para unificar la configuración básica del editor.

La configuración buscará ser simple, evitando reglas excesivamente restrictivas que ralenticen el desarrollo.

## Gestión del contenido

El contenido será inicialmente estático y estará almacenado en archivos TypeScript separados de los componentes visuales.

Ejemplo:

  src/content/
  ├── film.ts
  ├── cast.ts
  ├── crew.ts
  ├── gallery.ts
  └── links.ts

Los textos, imágenes, enlaces y datos del cortometraje no deberán escribirse directamente dentro de los componentes cuando puedan centralizarse en estos archivos.

Esta separación permitirá incorporar un CMS en el futuro sin tener que reconstruir la interfaz.

No se integrará un CMS durante la primera etapa del proyecto.

## Imágenes y contenido multimedia

Las imágenes principales se almacenarán inicialmente dentro del repositorio y se mostrarán utilizando `next/image`.

Se priorizarán formatos optimizados:

* WebP o AVIF para fotografías.
* SVG para logotipos e iconos.
* PNG únicamente cuando sea necesario.
* JPG para material original que todavía no haya sido convertido.

Estructura inicial sugerida:

  public/
  └── images/
      ├── hero/
      ├── gallery/
      ├── cast/
      └── press/

Los videos pesados, como el tráiler del cortometraje, no deberían almacenarse directamente en Git.

La plataforma de video todavía no está definida. El proyecto deberá permitir integrar contenido externo, como YouTube o Vimeo, cuando se tome esa decisión.

## Alcance inicial

Durante la primera etapa se priorizará una configuración sencilla y mantenible.

No se incorporarán inicialmente herramientas avanzadas de testing, automatización o control de calidad del repositorio, salvo que aparezca una necesidad concreta durante el desarrollo.

Las nuevas dependencias deberán agregarse solamente cuando resuelvan una necesidad real del proyecto.
