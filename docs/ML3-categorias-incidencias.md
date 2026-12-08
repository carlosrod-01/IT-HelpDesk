# ML3 — Categorías de incidencias

## Estado actual

Las incidencias permiten registrar un título, una descripción, una prioridad y un estado. Todavía no cuentan con una categoría para agruparlas.

## Propuesta

Añadir una categoría a cada incidencia para facilitar su organización y consulta. Las categorías iniciales serán:

- Hardware
- Software
- Red
- Accesos
- Otros

## Criterios de aceptación

- Cada incidencia debe tener una categoría.
- Al registrar una incidencia, se debe poder elegir una de las categorías propuestas.
- La categoría seleccionada debe mostrarse en la incidencia registrada.
- Debe ser posible filtrar las incidencias por categoría.

## Alcance de la implementación

La primera versión permitirá asignar una categoría al crear una incidencia y mostrarla en el listado. El filtro por categoría se incorporará en la vista de incidencias.

La aplicación conservará las categorías definidas en esta documentación: Hardware, Software, Red, Accesos y Otros.