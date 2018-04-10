A continuación se presenta el proyecto realizado para la materia EC3882 – Laboratorio de proyectos II de la Universidad Simón Bolívar.

En esta wiki explicamos los aspectos relacionados con hardware, firmware y software. En la sección de hardware se detalla acerca de las fuentes de alimentación, canales de adquisición y sensores. En la sección de firmware se explica acerca de la programación del módulo DEMOQE, y en la sección de software se detalla sobre la programación en alto nivel usada en el juego.

Este proyecto consiste en un juego de video cuyos controles tienen sensores de acelerómetro, efecto hall, potenciómetro y una fotorresistencia, los cuales se usan para adquirir data y ser recibidos por el módulo DEMOQE y son procesados con el microprocesador MC9S08QE128, el cual se encarga de realizar el muestreo de la señal y formar un paquete de data para ser enviado a una computadora. Por último la computadora recibe la data para realizar los movimientos en el juego, el cual está programado con un lenguaje de alto nivel.

A continuación podemos observar algunas imagenes del juego:

[[/images/juego.png]]

Esta imagen es el juego visto desde la computadora, y solo contiene la información del automovil y las herramientas que hay que recoger para puntuar. En las siguientes imagenes veremos la vista desde el teléfono, donde la barra aumenta su tamaño y se torna rojiza a medida que la velocidad aumente, los dos circulos representan el freno y la corneta, "score" representa la puntuación total del jugador, y el otro valor es el temporizador, que para ambas fotos se encuentra en 0.

[[/images/phone1.png]]

[[/images/phone2.png]]