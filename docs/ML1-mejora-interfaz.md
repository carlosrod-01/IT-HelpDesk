# ML1 — Plan de mejora de la interfaz gráfica

## Referencia
- Milestone: v1.1 — Mejora de la interfaz gráfica
- Issue del proyecto: #01 [DOCS] Documentar la mejora de la interfaz gráfica

## Objetivo
Definir una propuesta para mejorar la claridad, organización y facilidad de uso de la interfaz de IT-HelpDesk, manteniendo las funciones actuales.

## Estado actual
La página incluye una cabecera, contadores de incidencias por estado, un formulario para registrar incidencias y un listado de incidencias registradas. El listado cuenta con búsqueda por texto y filtro por estado. En pantallas estrechas, los paneles pasan a una sola columna.

La estructura y los estilos actuales están descritos en:
- `docs/03_diseno_html.md`
- `docs/04_diseno_css.md`
- `docs/05_diseno_javascript.md`

## Propuesta de mejora visual
- Dar más claridad a la jerarquía entre la cabecera, el título, las estadísticas y los paneles.
- Mantener un espaciado y estilo coherentes entre el formulario y las tarjetas de incidencias.
- Diferenciar visualmente los estados y las prioridades, manteniendo sus nombres visibles.
- Hacer más visibles los estados de foco y selección al usar los controles.
- Revisar la distribución en pantallas estrechas para que los elementos sigan siendo cómodos de usar.

## Funciones que se conservarán
- Registrar incidencias.
- Buscar por texto y filtrar por estado.
- Cambiar el estado y eliminar incidencias.