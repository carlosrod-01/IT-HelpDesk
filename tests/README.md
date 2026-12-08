# Pruebas manuales
Con el servidor iniciado:
1. Crear una incidencia válida: aparece con estado Abierta.
2. Intentar enviar campos vacíos: se rechaza.
3. Cambiar estado: se actualiza el contador.
4. Buscar un título y filtrar por estado: se muestran las coincidencias.
5. Reiniciar Java: se conservan los datos.
6. Eliminar una incidencia: desaparece y no vuelve tras reiniciar.
7. Abrir /api/tickets en el navegador: se obtiene JSON.

## Validación visual de ML1

Con la aplicación abierta en el navegador:

1. Comprobar que la cabecera y el título se distinguen claramente del contenido.
2. Revisar que las estadísticas y los paneles tienen un espaciado uniforme.
3. Confirmar que las prioridades y los estados se identifican visualmente y conservan sus nombres.
4. Usar el teclado para comprobar que los controles muestran un indicador de foco visible.

### Prueba en pantalla estrecha

1. Reducir el ancho de la ventana del navegador a menos de 760 px.
2. Comprobar que el formulario y el listado aparecen en una sola columna.
3. Confirmar que no aparece desplazamiento horizontal y que los controles siguen siendo utilizables.
4. Ampliar de nuevo la ventana y comprobar que el diseño vuelve a su distribución normal.

### Regresión visual y de interacción

1. Recorrer los controles con la tecla Tab y comprobar que el foco se ve claramente.
2. Confirmar que las etiquetas de prioridad y los estados siguen siendo legibles.
3. Cambiar el estado de una incidencia y comprobar que la selección se actualiza.
4. Verificar que buscar, filtrar y eliminar incidencias siguen disponibles.

## Pruebas de búsqueda y filtrado de ML2

1. Crear una incidencia cuyo título contenga una tilde, por ejemplo, “Revisión rápida”.
2. Buscar `revision` sin tilde y con espacios antes o después; debe aparecer la incidencia.
3. Buscar una parte del título usando mayúsculas y minúsculas; debe aparecer la misma coincidencia.

### Búsqueda combinada con filtro

1. Crear dos incidencias con títulos distintos y estados diferentes.
2. Buscar una palabra que coincida con una sola incidencia y seleccionar su estado; debe mostrarse esa incidencia.
3. Mantener la búsqueda y seleccionar otro estado; debe aparecer el mensaje de que no hay coincidencias.

### Restablecer búsqueda y filtro

1. Escribir un término de búsqueda y seleccionar un estado.
2. Pulsar **Limpiar filtros**.
3. Comprobar que el campo queda vacío, el selector vuelve a **Todos los estados** y se muestra el listado completo.

## Pruebas de categorías de ML3

### Registro y persistencia

1. Registrar una incidencia y elegir una categoría, por ejemplo, Hardware.
2. Comprobar que la categoría aparece en la incidencia.
3. Recargar la página y comprobar que la categoría se conserva.
4. Cambiar el estado de la incidencia y comprobar que la categoría sigue apareciendo.

### Filtro por categoría

1. Registrar dos incidencias con categorías distintas.
2. Elegir una categoría en el filtro y comprobar que solo aparecen las incidencias de esa categoría.
3. Elegir **Todas las categorías** y comprobar que vuelve a mostrarse el listado completo.

### Compatibilidad con incidencias anteriores

1. Usar datos de incidencias guardados antes de añadir las categorías.
2. Iniciar la aplicación y comprobar que esas incidencias aparecen con la categoría **Otros**.
3. Cambiar el estado de una incidencia antigua y comprobar que sigue apareciendo con esa categoría.