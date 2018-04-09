# MPU6050

[[images/mpu.png|width=220px]]

Este sensor es un giroscopio y acelerómetro cuya data es obtenida mediante I2C. Para este proyectó solo se utilizaron los ejes del acelerómetro para obtener el ángulo del sensor, específicamente el ángulo "roll". A continuación una ilustración de los ángulos que se pueden medir con este sensor:

[[images/roll.png]]

Para poder utilizar este sensor nos bastó con conectar los cuatro primeros pines que se ven en la primera imagen, donde VCC se conectó a un fuente de 3V, GND se conectó a la tierra del circuito, y SCL y SDA son los pines que se utilizan para la comunicación I2C.

En nuestro proyecto, este sensor se colocó en una estructura de madera, simulando un volante con el que se conduciría dentro de nuestro videojuego.

A continuación las especificaciones eléctricas del sensor:

[[Datasheet MPU6050|https://store.invensense.com/datasheets/invensense/MPU-6050_DataSheet_V3%204.pdf]]

Y la configuración y utilidad de los registros:

[[Registros MPU6050|https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf]]

# Sensor de efecto Hall (HAL504)

[[images/hall.jpg|width=250px]]

El sensor de efecto Hall se basa del efecto Hall para realizar las mediciones del campo magnético, si fluye una corriente por el sensor y si fluye un campo magnético en dirección vertical al sensor, se genera un voltaje de salida proporcional al campo magnético.

El sensor de efecto Hall usado es el HAL504, el cual se comporta como un interruptor unipolar que mantiene su salida alta (“1”) y cuando se le acerca un polo magnético sur a la cara superior del empaquetado su salida se pasa a baja (“0”). El sensor no responde a polos magnéticos norte en la cara superior del empaquetado.

Para más información del sensor revise el siguiente enlace [Datasheet Micronas Hall Effect Sensor Family](http://www.datasheetspdf.com/pdf/613291/Micronas/HAL501/1)

[[/images/Configuracion_hall.jpg]]

En la siguiente anterior observamos el uso de los pines y la resistencia de pull up que se debe colocar entre la alimentación (Vcc) y la señal de salida. Este sensor es alimentado con la fuente de 5 voltios ya montada en el pin de alimentación, se conectó el pin de tierra a la tierra común del circuito y el pin de señal fue conecta a una de las entradas del canal de adquisición digital.

Para usar el sensor de efecto Hall en el juego se realizó un cable de mayor longitud y se posiciono el sensor de efecto hall en la parte inferior de un pedal construido con madera, en la parte superior se colocó un imán y mediante un resorte se puede pisar el pedal hasta que se acerca el imán al sensor y así simular un pedal de freno. A continuación se muestran las imágenes del diseño del pedal.

[[/images/Pedal_hall.png|width=450px]]

# Fotorresistencia

[[images/fotoresistencia.jpg|width=250px]]

La fotorresistencia usada varía con un rango aproximado de 150k ohm sin luz y 10k ohm con la presencia de luz. Para el uso de la fotorresistencia como un sensor de tipo digital es necesario su acondicionamiento, para ello se implementó un comparador cuya entrada no inversora está conectada a la fuente de 5 voltios y la entrada inversora está conectada en paralelo a la fotorresistencia en un divisor de tensión conformado por una resistencia de 10k ohm y la fotorresistencia.

En la siguiente imagen vemos el montaje en el protoboard del acondicionamiento usando uno de los amplificadores sin usar del circuito integrado LM324.

[[/images/Acondicionamiento_LDR.png]]

# Potenciómetro

[[images/potenciometro.jpg|width=250px]]

El potenciometro es una resistencia variable que nos permite variar el voltaje de entrada al ADC y asi poder obterner varias medidas, para el acondicionamiento de esta señal usamos un divisor de voltaje compuesto de una resistencia de 10k ohm en serie con el potencio de tal forma que el potenciometro actua de resistencia variable.

En la siguiente imagen vemos el montaje en el protoboard con un potenciometro usado para realizar las pruebas.

[[/images/Montaje_potenciometro.png]]

Para el montaje final se usó un potenciómetro como el mostrado en la imagen inicial, colocado en un pedal hecho de madera y con la guía del potenciómetro entre el resorte con el fin de que al presionar el pedal se mueva el potenciómetro. Este pedal sustituye el potenciómetro colocado en la imagen previa y a continuación se muestra como está diseñado.

[[/images/Pedal_potenciometro1.png|width=450px]]
[[/images/Pedal_potenciometro2.png|width=450px]]