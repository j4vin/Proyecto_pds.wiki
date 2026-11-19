# Entrega 1

## Objetivo de la entrega

Construir el MVP de CrowdStarter con las funcionalidades prioritarias, un CRUD funcional y pruebas automatizadas, trabajando con historias de usuario y un flujo de desarrollo organizado.

## Alcance implementado

| Flujo | Historia |
|---|---|
| Registro e inicio de sesión | [HU00](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-00.md) |
| Crear una campaña | [HU01](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-01.md) |
| Listar campañas | [HU02](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-02.md) |
| Ver detalle | [HU03](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-03.md) |
| Buscar campañas | [HU04](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-04.md) |
| Editar una campaña | [HU05](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-05.md) |
| Eliminar o cancelar | [HU06](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-06.md) |
| Realizar aportes | [HU07](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-07.md) |
| Consultar aportes | [HU08](https://github.com/j4vin/Proyecto_pds/blob/develop/HU-08.md) |

El CRUD principal queda cubierto por crear, listar, buscar, ver detalle, editar y eliminar/cancelar campañas.

## Cómo ejecutar el sistema

### Requisitos

- Bun 1.4.2 o versión compatible.
- Puertos 5173 y 3000 disponibles.

### Pasos

1. Clonar https://github.com/j4vin/Proyecto_pds.
2. Instalar dependencias con bun install.
3. En una terminal, iniciar la API con bun run dev:server.
4. En otra terminal, iniciar Vue/Vite con bun run dev.
5. Abrir http://localhost:5173.

## Pruebas

- Ejecutar pruebas automatizadas con bun test.
- Compilar con bun run build.
- Las validaciones cubren lógica compartida, API y reglas de negocio.
- La estrategia acumulativa se describe en [[Proyecto ‐ Estrategia de Pruebas]].

## Evidencia

- [Video de la aplicación](https://youtu.be/O6EkOwl1mQY).
- [Repositorio](https://github.com/j4vin/Proyecto_pds).
- [Historias de usuario y criterios](https://github.com/j4vin/Proyecto_pds/tree/develop).
- [[Proyecto ‐ Evidencias]].

## Supuestos y dependencias

La aplicación necesita Bun y utiliza Vue, Vite y SQLite. Los supuestos generales y factores externos se mantienen en [[Proyecto ‐ Supuestos y Dependencias]].
