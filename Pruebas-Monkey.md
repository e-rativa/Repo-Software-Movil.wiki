# Pruebas de exploración aleatoria usando el Monkey de Android

La herramienta Monkey es un programa que se ejecuta directamente en tu dispositivo o emulador, y genera flujos pseudoaleatorios de eventos del usuario, como clics, entradas táctiles o gestos, así como una variedad de eventos a nivel del sistema. Puedes usar Monkey para probar las aplicaciones que estás desarrollando, de manera aleatoria pero repetible.

Las pruebas exploratorias se pueden lanzar tanto en emuladores como en dispositivos físicos, para nuestra aplicación nosotros usamos un dispositivo físico con el fin de realizar las pruebas en un ambiente cercano al de un usuario común y corriente.

### Hardware
* Samsung M31: Android 11, Procesador Octacore, 6GB RAM

### Modo de ejecución de pruebas
1. Conectar el teléfono Android al PC
2. Activar el modo debugging en el teléfono
3. Generar el APK de la app a probar
4. Desde Powershell en Windows (Terminal en otros SO) navegar a la carpeta de ubicación del APK.
5. Ejecutar el comando:
`adb shell monkey -p com.example.vinilos -v -v -v --throttle 100 20000`

### Conclusiones de las pruebas

Ejecutamos varias sesiones de pruebas, pudimos notar que algunas veces la sesión de pruebas se quedaba atorada en algunas de las vistas. Esto se debe a la naturaleza del monkey, ya que este envía eventos aleatorios y es común observar estos escenarios. 

Sin embargo durante la ejecución de las pruebas encontramos algunos comportamientos que no tuvimos oportunidad de probarlos con otras técnicas de pruebas. Por ejemplo notamos que el monkey lanzaba eventos relacionados mas con el sistema operativo, por ejemplo deslizar la barra de notificaciones o hacer tap sobre el botón de aplicaciones abiertas. Esto nos permitió conocer el comportamiento de nuestra aplicación mientras se interactúan con otras ventanas del sistema operativo, y como lo mencioné antes estos escenarios no se habían contemplado en las otras pruebas empleadas.

Como tal durante la ejecución de las sesiones de pruebas no se encontraron excepciones no controladas, por lo que las sesiones de prueba terminaron sin contratiempos.

### Evidencias
[Video de una de las sesiones de pruebas](https://youtu.be/MlNrMDgCYEw)

