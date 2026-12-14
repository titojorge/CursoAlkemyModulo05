# Feria Andina API

API REST de **Feria Andina**, un marketplace de cooperativas de la Quebrada y la Puna. Expone endpoints para consultar productos por cooperativa y operaciones administrativas protegidas por token.

## Stack

- Node.js + Express
- TypeScript (modo estricto)
- Vitest + Supertest para pruebas
- GitHub Actions para CI

## Requisitos

- Node.js 20.19 o superior
- npm
- Git

## Instalación

```bash
npm install
```

## Configuración

Copiá el archivo de ejemplo y ajustá los valores según tu entorno:

```bash
cp .env.example .env
```

En PowerShell:

```powershell
Copy-Item .env.example .env
```

Variables disponibles (`.env.example`):

| Variable | Descripción | Ejemplo |
|---|---|---|
| `PORT` | Puerto donde levanta la API | `3000` |
| `TOKEN_ADMIN` | Token requerido para rutas administrativas (`x-token-admin`) | `colocar-un-token-local` |

> No subas secretos al repositorio. Las credenciales se leen desde variables de entorno (`process.env`).

## Scripts

Los scripts están definidos en `package.json`:

| Comando | Qué hace |
|---|---|
| `npm run dev` | Levanta la API en modo desarrollo con recarga (`tsx watch`) |
| `npm run lint` | Verifica tipos con TypeScript (`tsc --noEmit`) |
| `npm test` | Ejecuta la suite de tests con Vitest |
| `npm run build` | Compila el proyecto a `dist/` (`tsconfig.build.json`) |
| `npm run check` | Ejecuta lint + tests |
| `npm run audit` | Revisa vulnerabilidades de dependencias (`--audit-level=high`) |

## Ejecución local

```bash
npm run dev
```

La API queda disponible (por defecto) en:

```text
http://localhost:3000
```

## Estructura del proyecto

```text
.
├── .github/
│   ├── workflows/
│   │   └── ci.yml                 # Pipeline de CI (lint, test, build)
│   └── pull_request_template.md   # Plantilla de PR
├── docs/
│   └── openapi.yaml               # Contrato OpenAPI de la API
├── src/
│   ├── app.ts                     # Configuración de Express y manejo de errores
│   ├── servidor.ts                # Punto de entrada (levanta el servidor)
│   ├── descuentos.ts              # Regla de negocio: descuento mayorista
│   ├── datos/
│   │   └── productos.ts           # Datos en memoria y operaciones de productos
│   ├── middlewares/
│   │   └── soloAdmin.ts           # Control de acceso para rutas administrativas
│   └── rutas/
│       └── productos.ts           # Rutas HTTP de productos
├── tests/
│   ├── descuentos.test.ts         # Tests de regla de negocio
│   └── productos.test.ts          # Tests de endpoints de productos
├── .env.example                   # Variables de entorno de ejemplo
├── AGENTS.md                      # Reglas de trabajo del repositorio
├── CHANGELOG.md                   # Historial de cambios
├── package.json
├── tsconfig.json
└── tsconfig.build.json
```

## API (estado actual)

La documentación del contrato está en `docs/openapi.yaml`.

### Endpoints implementados

#### `GET /productos?coop=<id>&pagina=<n>`
Lista productos de una cooperativa.

- **Query params**
  - `coop` (obligatorio, entero positivo): ID de cooperativa
  - `pagina` (opcional, entero positivo, por defecto `1`)
- **Respuestas**
  - `200`: array de productos (puede ser `[]`)
  - `400`: parámetros inválidos (`coop` o `pagina`)
  - `404`: cooperativa inexistente

Ejemplo:

```bash
curl "http://localhost:3000/productos?coop=1&pagina=1"
```

#### `DELETE /productos/:id`
Borra un producto (solo administración).

- **Header requerido**
  - `x-token-admin`: debe coincidir con `TOKEN_ADMIN`
- **Respuestas**
  - `204`: producto eliminado
  - `400`: `id` inválido
  - `401`: no autorizado (token faltante o incorrecto; también falla si `TOKEN_ADMIN` no está configurado)
  - `404`: producto inexistente

Ejemplo:

```bash
curl -X DELETE "http://localhost:3000/productos/1" \
  -H "x-token-admin: colocar-un-token-local"
```

### Reglas de comportamiento

- Validación de parámetros en la ruta/controlador antes de consultar datos.
- Lista vacía: responde `200` con `[]`.
- Recurso inexistente: responde `404`.
- Errores no controlados: responde `500` con mensaje genérico (`{"error":"Error interno"}`) y registra detalle en logs (sin exponer stack al cliente).
- Rutas que modifican datos (`POST`, `PUT`, `DELETE`) deben exigir `soloAdmin`.

## Pruebas y calidad

Ejecutar verificaciones locales:

```bash
npm run lint
npm test
npm run build
# o todo junto
npm run check
```

El CI (`.github/workflows/ci.yml`) corre en `push` y `pull_request` a `main` y ejecuta:

1. `npm ci`
2. `npm run lint`
3. `npm test`
4. `npm run build`

## Convenciones del proyecto

- Commits con **Conventional Commits**.
- Cambios acompañados por tests (priorizando reglas de negocio).
- Mantener alineados `README.md`, `docs/openapi.yaml` y `CHANGELOG.md` con el código real.
- Completar la plantilla de PR (`.github/pull_request_template.md`) con: qué cambia, por qué, cómo probarlo y riesgos.
- No agregar dependencias nuevas sin acuerdo del equipo.

## Documentación relacionada

- `AGENTS.md`: reglas operativas del repositorio
- `docs/openapi.yaml`: especificación OpenAPI
- `CHANGELOG.md`: historial de cambios
- `docs/PR-filtro-precio.md` (en rama `feat/filtro-precio`): descripción del PR de ejemplo para revisión
