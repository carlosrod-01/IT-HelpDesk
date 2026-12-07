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