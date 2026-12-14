# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-14

### Added

- Documentación de contrato OpenAPI para `/pedidos` (propuesta, no implementada en `main`).
- Sección de configuración, scripts y estructura del proyecto en `README.md`.

### Changed

- `README.md` regenerado a partir de `package.json`, `.env.example` y la estructura real del repositorio.
- `docs/openapi.yaml` alineado con las rutas reales de productos (`GET /productos`, `DELETE /productos/{id}`) y respuestas de error.

### Fixed

- Corrección de la documentación OpenAPI de borrado de productos (antes modelada con parámetros inconsistentes).

### Security

- Documentado el comportamiento fail-closed de `soloAdmin` cuando falta `TOKEN_ADMIN`.

## [1.0.0] - 2026-12-01

### Added

- API base de Feria Andina con Express + TypeScript.
- Endpoint `GET /productos` con validación de `coop` y `pagina`.
- Endpoint `DELETE /productos/:id` protegido por token administrativo.
- Regla de descuento mayorista (`calcularDescuento`) con tests de límites.
- Pipeline de CI (lint, tests, build) y plantilla de Pull Request.

[Unreleased]: https://github.com/titojorge/CursoAlkemyModulo05/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/titojorge/CursoAlkemyModulo05/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/titojorge/CursoAlkemyModulo05/releases/tag/v1.0.0

