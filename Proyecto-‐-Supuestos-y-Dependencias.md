# Proyecto - Supuestos y Dependencias

## Supuestos

- El usuario dispone de un navegador moderno y conexión para instalar dependencias.
- Bun 1.4.2 o una versión compatible está disponible para ejecutar la aplicación.
- Frontend y API se ejecutan con los puertos de desarrollo 5173 y 3000 disponibles.
- BASE_URL contiene solamente el origen HTTP o HTTPS que Cypress debe probar.
- Los datos generados por las pruebas son ficticios.
- La base SQLite temporal utilizada en E2E puede eliminarse al terminar.
- La rama develop concentra la integración antes de llevar cambios estables a main.

## Dependencias de aplicación

- Vue y Vite para la interfaz.
- Bun para runtime, paquetes, servidor y pruebas.
- SQLite para persistencia.
- Cypress y Electron para automatización del navegador.

## Dependencias externas de CI/CD

- GitHub aloja el repositorio y entrega eventos mediante webhook.
- Jenkins requiere que su VM y agente Docker estén activos.
- Slack debe aceptar el webhook configurado como credencial en Jenkins.
- Jenkins se publica por HTTPS mediante Caddy y DuckDNS.
- La descarga inicial de dependencias requiere conectividad de red.

## Limitaciones conocidas

- Jenkins y sus artefactos requieren autenticación.
- La retención configurada conserva 15 ejecuciones y artefactos de las últimas 5.
- La aplicación se levanta durante E2E; el pipeline no constituye un despliegue permanente.
- El estado del commit en GitHub es informativo y puede no publicarse si el token carece de permisos; esto no oculta el resultado de las pruebas.
- Los selectores E2E dependen de textos, roles y estructura visible; se recomienda ampliar el uso de identificadores estables.
