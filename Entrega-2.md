# Entrega 2

## 1. Objetivo de la Entrega 2

Incorporar integración continua mediante Jenkins para ejecutar siempre el mismo proceso de instalación, pruebas y compilación, detectar errores temprano, conservar trazabilidad y conectar GitHub con las notificaciones del equipo.

## 2. Qué se implementó

- Jenkins instalado y configurado en una VM.
- Pipeline versionado en Jenkinsfile.
- Webhook de GitHub para iniciar trabajos automáticamente.
- Reportes JUnit, logs y artefactos.
- Notificaciones del resultado.
- HU09: gestión de perfil.
- HU10: campañas favoritas.
- Pruebas automatizadas para las funcionalidades agregadas.

## 3. Arquitectura e infraestructura

- Jenkins corre en una VM Ubuntu de Azure.
- Controlador y agente se ejecutan en contenedores Docker separados.
- Caddy publica Jenkins mediante HTTPS en crowdstarter-jenkins.duckdns.org.
- GitHub envía eventos al endpoint /github-webhook/.
- La aplicación no permanece desplegada: Jenkins la levanta durante las pruebas.
- La base de datos de E2E es un archivo SQLite temporal.

**Flujo:** GitHub → webhook → Jenkins → agente Docker → pruebas/build → artefactos y notificación.

## 4. Pipeline CI/CD

El trabajo crowdstarter-ci sigue la rama develop. Un push o merge a esa rama inicia la ejecución mediante el webhook.

Etapas actuales:

1. Obtener código.
2. Publicar estado informativo en GitHub.
3. Instalar dependencias.
4. Ejecutar pruebas Bun y generar JUnit.
5. Compilar el frontend.
6. Preparar Cypress.
7. Ejecutar E2E.
8. Archivar reportes, logs, capturas, videos y el build.
9. Notificar el resultado.

Un error en pruebas o build marca la ejecución como fallida.

## 5. Integraciones

### GitHub ↔ Jenkins

El repositorio dispone de un webhook push activo dirigido a:

https://crowdstarter-jenkins.duckdns.org/github-webhook/

La ejecución automática queda identificada por la causa “Started by GitHub push”.

### Jenkins ↔ Slack

Jenkins utiliza una credencial protegida para enviar el resultado SUCCESS o FAILURE, nombre del trabajo, número de ejecución, commit y enlace. El webhook no se almacena en el repositorio ni se imprime en los logs.

La evidencia histórica de la Entrega 2 usó Discord como canal alternativo; el pipeline actual conserva esa integración y además notifica a Slack.

## 6. Cómo ejecutar y comprobar

- Abrir [Jenkins](https://crowdstarter-jenkins.duckdns.org/) e iniciar sesión.
- Seleccionar crowdstarter-ci.
- Para ejecución manual, elegir “Construir ahora”.
- Para probar el webhook, integrar un cambio a develop y no iniciar el trabajo manualmente.
- Revisar la causa, el SHA, los resultados JUnit y los artefactos.
- Verificar la notificación al finalizar el pipeline.

## 7. Mejoras de la aplicación

### HU09 — Gestionar perfil

Permite consultar y modificar nombre/correo, cambiar contraseña y eliminar la cuenta con confirmación. La eliminación se bloquea si existen campañas activas y los aportes se conservan mediante anonimización.

- [Historia y pruebas HU09](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-09.md).

### HU10 — Campañas favoritas

Permite guardar y quitar campañas, mantener favoritas entre sesiones y aislarlas por cuenta. Las campañas canceladas dejan de aparecer a otros usuarios.

- [Historia y pruebas HU10](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-10.md).

## 8. Pruebas y relación con CI

La ejecución histórica [Jenkins #10](https://crowdstarter-jenkins.duckdns.org/job/crowdstarter-ci/10/) aprobó:

- 137 pruebas Bun.
- 14 escenarios Cypress.
- Build Vite.
- Disparo automático por GitHub.

Los resultados se publicaron como JUnit y los recursos se archivaron como artefactos.

## 9. Problemas encontrados y soluciones

| Problema | Solución |
|---|---|
| El formato ANSI dificultaba leer el resumen Cypress en Jenkins. | Se conservó la captura y se transcribió la tabla en el índice de evidencia. |
| La base de desarrollo podía contaminarse con datos E2E. | Se agregó una base SQLite temporal por ejecución. |
| Procesos de API o frontend podían quedar activos. | El script registra limpieza automática al finalizar o fallar. |
| Una publicación informativa del estado GitHub podía bloquear pruebas. | Se volvió no bloqueante para que prevalezca el resultado real del pipeline. |

## Evidencias

- [Documento técnico de Entrega 2](https://github.com/j4vin/Proyecto_pds/blob/develop/docs/ENTREGA-2.md).
- [Operación de Jenkins](https://github.com/j4vin/Proyecto_pds/blob/develop/docs/CI-CD.md).
- [Capturas y resultados](https://github.com/j4vin/Proyecto_pds/tree/develop/docs/evidencias/entrega-2).
- [Cápsula de Entrega 2](https://youtu.be/Fn5n3GNrePk).
