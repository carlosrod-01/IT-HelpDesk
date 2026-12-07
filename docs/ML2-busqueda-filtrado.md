# ML2 — Mejora de la búsqueda y el filtrado

## Referencia
- Milestone: v1.2 — Mejora de la búsqueda y el filtrado de incidencias
- Issue: #04 [DOCS] Documentar la búsqueda y el filtrado de incidencias

## Objetivo
Definir mejoras para que encontrar incidencias por texto y estado sea claro y sencillo, conservando las funciones actuales.

## Estado actual
La aplicación permite buscar incidencias por texto y filtrar el listado por estado. Las pruebas manuales generales están descritas en `tests/README.md`.

## Alcance
Documentar el comportamiento actual, proponer mejoras para la búsqueda y el filtrado, y establecer cómo comprobaremos que funcionan.

## Propuesta de mejora

- Buscar coincidencias parciales en el título, sin distinguir entre mayúsculas y minúsculas.
- Permitir combinar la búsqueda por texto con el filtro por estado.
- Mostrar un mensaje claro cuando no haya incidencias que coincidan.
- Facilitar volver a ver todas las incidencias al borrar el texto de búsqueda y seleccionar todos los estados.

## Criterios de aceptación

- La búsqueda encuentra coincidencias parciales en el título y no distingue mayúsculas de minúsculas.
- La búsqueda por texto y el filtro por estado se pueden usar a la vez.
- Si no hay coincidencias, aparece un mensaje que lo indica.
- Al borrar la búsqueda y quitar el filtro de estado, vuelve a mostrarse el listado completo.
- Las funciones de búsqueda y filtrado siguen respondiendo al actualizar la página.