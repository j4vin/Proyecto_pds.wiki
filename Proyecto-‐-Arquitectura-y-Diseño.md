# Proyecto - Arquitectura y Diseño

## Arquitectura de la aplicación

**Flujo:** Navegador → frontend Vue/Vite (puerto 5173) → proxy /api → API Bun (puerto 3000) → SQLite.

El frontend concentra las vistas y componentes. La API aplica autenticación, validaciones y reglas del dominio. SQLite conserva usuarios, campañas, aportes, perfiles y favoritas.

## Estructura principal

| Ruta | Responsabilidad |
|---|---|
| src/ | Interfaz Vue y componentes. |
| server/ | API, autenticación, persistencia y reglas del backend. |
| shared/ | Validaciones y lógica reutilizada. |
| cypress/e2e/ | Flujos E2E organizados por historia de usuario. |
| scripts/ | Inicio del entorno E2E y notificaciones. |
| Jenkinsfile | Pipeline como código. |
| docs/ | Documentación y evidencias versionadas. |

## Arquitectura de CI/CD

**Flujo:** push o merge a develop → webhook de GitHub → Jenkins crowdstarter-ci → pruebas y build → artefactos → Slack.

Etapas principales:

1. Obtener el código e instalar dependencias.
2. Ejecutar pruebas Bun.
3. Compilar el frontend con Vite.
4. Levantar API, frontend y una base SQLite temporal.
5. Ejecutar Cypress en modo headless.
6. Publicar JUnit, videos, capturas y logs.
7. Notificar el resultado en Slack.

## Decisiones relevantes

- El pipeline y sus etapas están versionados en Jenkinsfile.
- BASE_URL configura el origen probado sin fijarlo dentro de Cypress.
- Cada ejecución E2E crea una base SQLite temporal y la elimina al finalizar.
- API y frontend se detienen mediante limpieza automática incluso cuando una prueba falla.
- Jenkins falla cuando falla una prueba Bun, el build o un escenario E2E.
- Los problemas informativos al publicar el estado de GitHub no impiden ejecutar las pruebas.
