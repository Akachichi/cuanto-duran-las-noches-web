# Cuánto duran las noches

Sitio web oficial del cortometraje **Cuánto duran las noches**.

---

## Stack tecnológico

| Tecnología | Versión |
|------------|----------|
| Node.js | Última versión LTS |
| Next.js | Última versión estable |
| React | Última versión estable compatible con Next.js |
| TypeScript | 5.x |
| pnpm | Gestor de paquetes |
| Tailwind CSS | 4.x |
| ESLint | 9.x |
| Prettier | 3.x |

---

## Requisitos

Antes de comenzar, asegurarse de tener instalado:

- Git
- Node.js (LTS)
- pnpm

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Akachichi/cuanto-duran-las-noches-web.git
```

```bash
cd cuanto-duran-las-noches-web
```

### 2. Instalar dependencias

```bash
pnpm install
```

### 3. Ejecutar el proyecto

```bash
pnpm dev
```

Abrir:

```
http://localhost:3000
```

---

## Scripts disponibles

| Script | Descripción |
|---------|-------------|
| `pnpm dev` | Inicia el servidor de desarrollo |
| `pnpm build` | Genera la versión de producción |
| `pnpm start` | Ejecuta la versión compilada |
| `pnpm lint` | Ejecuta ESLint |
| `pnpm format` | Formatea el proyecto con Prettier |
| `pnpm format:check` | Verifica el formato |

---

## Flujo de trabajo

Nunca trabajar directamente sobre `main` ni `development`.

Crear siempre una rama nueva:

```bash
git switch development
git pull

git switch -c feature/nombre-feature
```

Cuando el trabajo esté terminado:

```
feature/*
        ↓
Pull Request
        ↓
development
```

Y únicamente cuando exista una versión estable:

```
development
      ↓
Pull Request
      ↓
main
```

---

## Decisiones técnicas

### Framework

- Next.js
- App Router

### Lenguaje

- TypeScript (`strict`)

### Estilos

- Tailwind CSS
- CSS Modules

### Componentes

- Componentes propios
- No se utiliza una librería de componentes

### Contenido

Inicialmente el contenido será estático y estará separado de los componentes mediante archivos TypeScript.

En el futuro podrá integrarse un CMS si el proyecto lo requiere.

---

## Convenciones

### Commits

Se utilizarán Conventional Commits.

Ejemplos:

```
feat: add hero section

fix: correct mobile navigation

docs: update README

refactor: simplify footer
```

### Ramas

```
feature/*
fix/*
refactor/*
docs/*
chore/*
```

## Claude Code

El proyecto incluye configuración compartida para Claude Code.

### Extensión recomendada

Instalar la extensión oficial **Claude Code** desde VS Code.

La extensión aparecerá automáticamente como recomendada al abrir el repositorio.

### Contexto del proyecto

Claude Code utiliza:

- `CLAUDE.md` para las reglas generales del proyecto.
- `.claude/skills/` para procedimientos reutilizables.

### Skills disponibles

| Comando | Uso |
|---|---|
| `/create-component` | Crear componentes siguiendo la arquitectura del proyecto |

Las skills forman parte del repositorio y no requieren instalación adicional.