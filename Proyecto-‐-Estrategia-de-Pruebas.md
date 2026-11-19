# Proyecto - Estrategia de Pruebas

## Objetivo

Verificar reglas del dominio, API, componentes y flujos completos de usuario, y ejecutar la misma validación automáticamente antes de considerar estable un cambio.

## Capas de prueba

| Capa | Herramienta | Alcance |
|---|---|---|
| Lógica y validaciones | Bun Test | Funciones compartidas, reglas y validación de datos. |
| Backend e integración | Bun Test | Autenticación, campañas, catálogo, aportes, perfil y favoritas. |
| Componentes | Bun Test | Comportamiento aislado de componentes seleccionados. |
| Interfaz E2E | Cypress | Flujos reales de autenticación, creación, edición, perfil y favoritas. |
| Compilación | Vite | Verifica que el frontend pueda generar un artefacto de producción. |

## Estado automatizado actual

- **137 pruebas Bun** aprobadas.
- **24 escenarios Cypress** aprobados.
- **5 especificaciones E2E** asociadas a HU00, HU01, HU05, HU09 y HU10.
- Build Vite aprobado.
- Ejecución E2E en Electron headless.

## Ejecución local

1. Instalar dependencias: bun install.
2. Ejecutar pruebas Bun: bun test.
3. Compilar: bun run build.
4. Ejecutar el ciclo E2E aislado: BASE_URL=http://localhost:5173 bash scripts/ci-e2e.sh.

También es posible levantar API y frontend por separado y ejecutar bun run test:e2e.

## Estrategia de datos E2E

- Cada ejecución de CI crea un archivo SQLite temporal.
- El servidor recibe DATABASE_PATH para no utilizar datos reales.
- Los escenarios generan cuentas y campañas de prueba.
- Cypress limpia o aísla sesiones mediante sus helpers.
- Al finalizar se detienen los servicios y se elimina el directorio temporal.

## Criterio de resultado

El pipeline se considera fallido si falla una prueba Bun, el build o una prueba E2E. Jenkins recopila resultados JUnit siempre y archiva reportes, logs, videos y capturas disponibles.

## Evolución por entrega

- [[Entrega 1]]: pruebas automatizadas junto al MVP y CRUD.
- [[Entrega 2]]: ejecución repetible en Jenkins y trazabilidad.
- [[Entrega 3]]: ampliación a 24 E2E, base temporal, BASE_URL, webhook y Slack.
