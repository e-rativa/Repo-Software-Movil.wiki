# Pruebas de accesibilidad

Nuestras pruebas de accesibilidad las desarrollamos con la herramienta "Test de Accesibilidad" de google. El link de descarga de la aplicación es el siguiente: https://play.google.com/store/apps/details?id=com.google.android.apps.accessibility.auditor.

Esta herramienta nos ayuda a identificar problemas de accesibilidad relacionados con contraste de elementos, tamaño de los elementos "clickeables", descripción de elementos, entre otros.

## Pasos para ejecutar el test de accesibilidad
1. Instalar la aplicación "Test de Accesibilidad" en el dispositivo.
2. Activar la herramienta en configuración -> Accesibilidad.
3. Ejecutar la aplicación bajo pruebas
4. Ejecutar la grabación de accesibilidad

## Dinámica de las pruebas
Al momento de ejecutar las pruebas seguimos esta estrategia:
1. Instalar la app y correr el test de accesibilidad
2. Revisar el reporte de accesibilidad para identificar los problemas a corregir.
3. Ajustar los elementos de la aplicación con base en el reporte de accesibilidad.
4. Actualizar la aplicación en el dispositivo con los cambios hechos.
5. Ejecutar nuevamente el test de accesibilidad para asegurar la corrección de los errores.

## Hallazgos y Correcciones

Cuando se ejecutaron las pruebas iniciales el reporte de accesibilidad arrojó 32 errores. Estos errores estaban relacionados con el tamaño de algunos elementos clickeables (Listado de coleccionistas), problemas de contraste en algunos botones (Botones de creación) y elementos de los formularios (hint de elementos de edición), y también se encontraron problemas con algunos nombres descriptivos de elementos que se encontraban repetidos.

Con base en estos errores se creó una rama en el repositorio "feature/correcciones-accesibilidad" donde se abordaron uno a uno los problemas de accesibilidad encontrados.

Finalmente actualizamos nuestra aplicación y ejecutamos nuevamente las pruebas de accesibilidad con la finalidad de evidenciar que los errores reportados en la prueba inicial ya no se reflejan en el reporte. En el reporte de accesibilidad final se reflejan algunos errores nuevos que no se reflejaron en el reporte inicial lo cual nos indica que en el futuro se debe volver a ajustar algunos elementos.

## Evidencias

* [Pruebas-Accesibilidad-Iniciales](https://youtu.be/8K8H-4Hjm1Q)  
* [Pruebas-Accesibilidad-Finales](https://youtu.be/lA-VMFh4IiY)
