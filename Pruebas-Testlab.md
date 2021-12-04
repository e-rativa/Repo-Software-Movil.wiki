# Pruebas de exploración aleatoria usando Test Lab de Firebase

Firebase Test Lab es una infraestructura de prueba de apps basada en la nube que te permite probar tus aplicaciones en una gran variedad de dispositivos y configuraciones a fin de que tengas una idea más clara de cómo será la experiencia para los usuarios activos.

Una de las cualidades de Test Lab es que permite ejecutar pruebas en dispositivos reales, lo cual permite ejecutar las pruebas en ambientes reales como lo harían los usuarios finales del app.

Nosotros ejecutamos pruebas en 3 dispositivos diferentes para evaluar el comportamiento del app de vinilos en diferentes versiones de android.

## Pruebas Pixel 3, nivel de API 28
### Resultado de las pruebas
1. Las pruebas fallaron con una excepción grave: [Link Issue](https://github.com/e-rativa/Repo-Software-Movil/issues/101)
2. Se encontró un warning de accesibilidad relacionado con texto hablado de la imagen: "com.example.vinilos:id/imageView". El texto hablado esta duplicado.
3. Video de ejecución de las pruebas: [Link-Video](https://storage.googleapis.com/test-lab-ri1f3d0ibd7yq-wn4khhbs8ihpx/web-build_2021-12-04T04%3A30%3A09.850Z_c1qu/blueline-28-en_US-portrait/video.mp4)

## Pruebas SM-F916U1, nivel de API 30
### Resultado de las pruebas
1. Las pruebas se ejecutaron sin errores ni excepciones graves.
2. Se encontraron 24 problemas de accesibilidad relacionados con tamaño de objetos táctiles, contraste bajo y Etiquetas de contenido. [Errores-Accesibilidad-SM-F916U1.pdf](https://github.com/e-rativa/Repo-Software-Movil/files/7653339/Errores-Accesibilidad-SM-F916U1.pdf)
3. Video de ejecución de las pruebas: [Link-Video](https://storage.googleapis.com/test-lab-ri1f3d0ibd7yq-wn4khhbs8ihpx/web-build_2021-12-04T04%3A40%3A14.980Z_eb8d/f2q-30-en_US-portrait/video.mp4)

## Pruebas SM-G9600, nivel de API 26
### Resultado de las pruebas
1. Las pruebas se ejecutaron sin errores ni excepciones graves.
2. Se encontraron 27 problemas de accesibilidad relacionados con tamaño de objetos táctiles, contraste bajo y Etiquetas de contenido. [Errores-Accesibilidad-SM-G9600.pdf](https://github.com/e-rativa/Repo-Software-Movil/files/7653350/Errores-Accesibilidad-SM-G9600.pdf)
3. Video de ejecución de las pruebas: [Link-Video](https://storage.googleapis.com/test-lab-ri1f3d0ibd7yq-wn4khhbs8ihpx/web-build_2021-12-04T04%3A53%3A06.635Z_kycl/starqltechn-26-en_US-portrait/video.mp4)
