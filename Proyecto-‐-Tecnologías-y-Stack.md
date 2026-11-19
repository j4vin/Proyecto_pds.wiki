# Proyecto - Tecnologías y Stack

## Stack de la aplicación

| Tecnología | Uso en CrowdStarter | Relación con las pruebas |
|---|---|---|
| JavaScript | Lenguaje del frontend, backend y pruebas. | Permite compartir lenguaje y utilidades en todas las capas. |
| Vue 3 | Interfaz de usuario basada en componentes. | Cypress verifica la interfaz desde la perspectiva del usuario. |
| Vite | Desarrollo, compilación y servidor de previsualización. | Jenkins compila la aplicación y levanta el resultado para E2E. |
| Bun | Runtime, dependencias, servidor y test runner. | Ejecuta 137 pruebas automatizadas y genera JUnit en CI. |
| SQLite | Persistencia local de usuarios, campañas, aportes y favoritas. | E2E usa una base temporal aislada en cada ejecución. |
| Cypress | Automatización E2E/UI. | Ejecuta 24 flujos en Electron headless y conserva videos, capturas y JUnit. |

## Integración continua

| Herramienta | Función |
|---|---|
| Jenkins | Orquesta instalación, pruebas, build, E2E, reportes y notificaciones. |
| GitHub | Aloja el código, PR, ramas y webhook que inicia Jenkins. |
| Slack | Recibe el resultado final SUCCESS/FAILURE del pipeline. |
| Docker | Ejecuta el controlador y agente de Jenkins en contenedores separados. |
| Azure | Aloja la VM utilizada por Jenkins. |
| Caddy | Publica Jenkins mediante HTTPS. |

## Justificación de Cypress

Cypress es una alternativa E2E equivalente a Selenium permitida por el objetivo de la asignatura. Se mantuvo porque ya forma parte del proyecto, es compatible con Vue/Vite, automatiza navegadores, funciona en modo headless y produce evidencia útil para Jenkins.

## Versiones del entorno comprobado

- Bun 1.4.2.
- Cypress 16.1.1.
- Node.js 22.23.4 en el agente Jenkins.
- Java 21 para Jenkins.
