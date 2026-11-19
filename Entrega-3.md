# Entrega 3

## 1. Objetivo de la Entrega 3

Incorporar pruebas de interfaz E2E que recorran flujos críticos como un usuario real, ejecutarlas automáticamente en Jenkins y conservar evidencia y notificaciones del resultado.

## 2. Herramienta E2E elegida

Se utiliza **Cypress 16.1.1** como alternativa equivalente a Selenium.

La elección se justifica porque:

- Ya estaba integrada con Vue y Vite.
- Automatiza interacción real con la interfaz.
- Se ejecuta en Electron headless dentro de Jenkins.
- Permite controlar solicitudes, sesiones y datos de prueba.
- Genera videos, capturas ante fallos y reportes JUnit.

## 3. Set de pruebas E2E

El proyecto contiene **24 pruebas E2E**, distribuidas en cinco especificaciones.

### HU00 — Autenticación y acceso

| Caso | Qué valida |
|---|---|
| HU00-CY-01 | Registra una cuenta y abre el inicio privado. |
| HU00-CY-02 | Muestra campos obligatorios y rechaza datos inválidos. |
| HU00-CY-03 | Cierra sesión y permite volver a ingresar. |
| HU00-CY-04 | Rechaza credenciales incorrectas y permite reintentar. |
| HU00-CY-05 | Redirige una ruta privada al inicio de sesión. |

### HU01 — Crear campaña

| Caso | Qué valida |
|---|---|
| HU01-CY-01 | Crea un borrador y muestra todos sus datos. |
| HU01-CY-02 | Informa todos los campos obligatorios sin crear datos. |
| HU01-CY-03 | Rechaza una meta no positiva y una fecha vencida. |
| HU01-CY-04 | Rechaza archivos que no sean imágenes admitidas. |
| HU01-CY-05 | Cancelar vuelve a Mis campañas sin guardar un borrador. |

### HU05 — Editar campaña

| Caso | Qué valida |
|---|---|
| HU05-CY-01 | Precarga, guarda y persiste sin reemplazar la imagen. |
| HU05-CY-02 | Permite seleccionar y guardar una nueva imagen. |
| HU05-CY-03 | Muestra validaciones y conserva los datos guardados. |
| HU05-CY-04 | Cancelar vuelve al detalle sin guardar cambios. |
| HU05-CY-05 | Una campaña activa o cancelada no permite editar. |
| HU05-CY-06 | Otro usuario no puede editar ni acceder al borrador. |

### HU09 — Gestionar perfil

| Caso | Qué valida |
|---|---|
| HU09-CY-01 | Consulta y modifica datos y cambia la contraseña. |
| HU09-CY-02 | Exige escribir exactamente “entiendo” antes de eliminar. |
| HU09-CY-03 | Impide eliminar una cuenta que creó una campaña activa. |
| HU09-CY-04 | Conserva aportes después de eliminar la cuenta aportante. |

### HU10 — Campañas favoritas

| Caso | Qué valida |
|---|---|
| HU10-CY-01 | Lista vacía, guardado, persistencia entre sesiones y eliminación. |
| HU10-CY-02 | Aísla cuentas y oculta una campaña cancelada. |
| HU10-CY-03 | Un error permite reintentar sin fingir éxito ni perder la favorita. |
| HU10-CY-04 | Mis favoritas requiere iniciar sesión. |

### Escenarios críticos cubiertos

- Autenticación, cierre de sesión y permisos.
- Creación y edición de campañas.
- Validaciones de formularios e imágenes.
- Restricciones por estado y propiedad.
- Navegación y cancelación sin guardar.
- Actualización de perfil y contraseña.
- Eliminación y anonimización de cuenta.
- Persistencia y privacidad de favoritas.

[Código de las pruebas E2E](https://github.com/j4vin/Proyecto_pds/tree/develop/cypress/e2e).

## 4. Cómo ejecutar local

### Prerrequisitos

- Bun 1.4.2 o compatible.
- Bash y curl.
- Dependencias de sistema necesarias para Cypress.
- Puertos 5173 y 3000 disponibles.

### Ejecución equivalente a CI

1. Instalar: bun install --frozen-lockfile.
2. Compilar: bun run build.
3. Ejecutar: BASE_URL=http://localhost:5173 bash scripts/ci-e2e.sh.

El script crea una base SQLite temporal, inicia la API y Vite Preview, espera que ambos respondan, ejecuta Cypress y limpia los procesos y datos temporales.

### Ejecución manual

1. Iniciar API: bun run dev:server.
2. Iniciar frontend: bun run dev.
3. Ejecutar en otra terminal: bun run test:e2e.
4. Para modo interactivo: bun run test:e2e:open.

## 5. Integración con CI/CD

El pipeline se encuentra en [Jenkinsfile](https://github.com/j4vin/Proyecto_pds/blob/develop/Jenkinsfile). La etapa **Pruebas E2E** ejecuta scripts/ci-e2e.sh después de aprobar pruebas Bun y build.

### Disparador automático

- El trabajo Jenkins sigue develop.
- GitHub envía eventos push al webhook de Jenkins.
- Un merge o push a develop inicia crowdstarter-ci automáticamente.
- La ejecución #18 confirmó el disparo sin utilizar “Construir ahora”.

### Variables y aislamiento

- BASE_URL define el origen que Cypress debe probar.
- DATABASE_PATH apunta a un SQLite temporal.
- APP_ORIGIN mantiene el origen permitido por la API.
- Cypress se ejecuta en Electron headless con video habilitado.

### Resultado y artefactos

- Una falla E2E hace fallar el comando y el pipeline.
- Jenkins procesa los XML JUnit.
- Se archivan reports/, cypress/screenshots/ y cypress/videos/.
- El directorio dist/ se archiva cuando la ejecución es exitosa.
- Slack recibe el resultado al finalizar.

## 6. Evidencias

### Ejecución automática validada

[Jenkins #18](https://crowdstarter-jenkins.duckdns.org/job/crowdstarter-ci/18/) se inició por el merge de la PR #5 en develop y terminó con **SUCCESS**.

| Verificación | Resultado |
|---|---:|
| Pruebas Bun | 137 aprobadas |
| Cypress | 24 de 24 aprobadas |
| Build Vite | Correcto |
| Disparo por webhook | Correcto |
| Reportes y videos archivados | Correcto |
| Notificación a Slack | Correcta |

Los logs de la ejecución muestran “Started by GitHub push”, el resumen de Cypress y “Notificacion enviada a Slack.” El canal recibió el mensaje “CrowdStarter: SUCCESS” para crowdstarter-ci #18.

### Cambios integrados

- [PR #3](https://github.com/j4vin/Proyecto_pds/pull/3): BASE_URL, ejecución aislada y Slack.
- [PR #4](https://github.com/j4vin/Proyecto_pds/pull/4): cinco pruebas de autenticación.
- [PR #5](https://github.com/j4vin/Proyecto_pds/pull/5): cinco pruebas de creación de campañas.

### Evidencia ante fallos

Cypress guarda capturas en cypress/screenshots/ y videos en cypress/videos/. Jenkins archiva ambas rutas incluso cuando el resultado no es exitoso, junto con los XML y logs disponibles.

## 7. Problemas encontrados y soluciones

| Problema | Solución |
|---|---|
| Interceptar una solicitud multipart de creación produjo una respuesta 422. | Se eliminó la alteración del cuerpo y se probó el flujo real con la API. |
| Varias autenticaciones consecutivas podían activar el límite HTTP 429. | Se reutilizaron sesiones con cy.session y se respeta Retry-After antes de reintentar. |
| La publicación del estado del commit recibía 403 por permisos del token. | Se dejó como integración informativa y no bloqueante; las pruebas siguen determinando el resultado. |
| Era posible confundir la ausencia de un mensaje mientras Jenkins seguía ejecutando. | La notificación se envía en la fase final, una vez conocido SUCCESS o FAILURE. |
| Los datos E2E podían afectar la base de desarrollo. | Cada ejecución usa y elimina una base SQLite temporal. |

## 8. Pendientes y mejoras futuras

- Ampliar identificadores data-testid en componentes para reducir selectores dependientes del texto.
- Cubrir listado, búsqueda, detalle, aportes y eliminación con E2E adicionales.
- Ejecutar los flujos en más de un navegador.
- Otorgar al token de GitHub permiso para publicar estados en el fork.
- Incorporar capturas versionadas de Jenkins #18 y Slack si el equipo desea evidencia accesible sin autenticación.

## Definition of Done

- [x] Existe un set E2E/UI: 24 pruebas.
- [x] Cubre escenarios críticos documentados.
- [x] Se ejecuta automáticamente en Jenkins.
- [x] El pipeline falla si falla una prueba E2E.
- [x] Jenkins conserva logs, JUnit, videos y capturas disponibles.
- [x] Slack informa el resultado del pipeline.
- [x] Se utiliza BASE_URL.
- [x] Se ejecuta en modo headless.
- [x] Existe una estrategia aislada para la base de datos.
