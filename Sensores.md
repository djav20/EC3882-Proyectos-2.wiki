## MPU6050

[[images/mpu.png|width=220px]]

Este sensor es un giroscopio y acelerómetro cuya data es obtenida mediante I2C. Para este proyectó solo se utilizaron los ejes del acelerómetro para obtener el ángulo del sensor, específicamente el ángulo "roll". A continuación una ilustración de los ángulos que se pueden medir con este sensor:

[[images/roll.png]]

Para poder utilizar este sensor nos bastó con conectar los cuatro primeros pines que se ven en la primera imagen, donde VCC se conectó a un fuente de 3V, GND se conectó a la tierra del circuito, y SCL y SDA son los pines que se utilizan para la comunicación I2C.

En nuestro proyecto, este sensor se colocó en una estructura de madera, simulando un volante con el que se conduciría dentro de nuestro videojuego.

A continuación las especificaciones eléctricas del sensor:

[[Datasheet MPU6050|https://store.invensense.com/datasheets/invensense/MPU-6050_DataSheet_V3%204.pdf]]

Y la configuración y utilidad de los registros:

[[Registros MPU6050|https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf]]


## Sensor de efecto Hall (HAL504)

[[images/hall.jpg|width=250px]]

El sensor de efecto Hall se basa del efecto Hall para realizar las mediciones del campo magnético, si fluye una corriente por el sensor y si fluye un campo magnético en dirección vertical al sensor, se genera un voltaje de salida proporcional al campo magnético.

El sensor de efecto Hall usado es el HAL504, el cual se comporta como un interruptor unipolar que mantiene su salida alta (“1”) y cuando se le acerca un polo magnético sur a la cara superior del empaquetado su salida se pasa a baja (“0”). El sensor no responde a polos magnéticos norte en la cara superior del empaquetado.

Para más información del sensor revise el siguiente enlace [Datasheet Micronas Hall Effect Sensor Family](http://www.datasheetspdf.com/pdf/613291/Micronas/HAL501/1)

[[/images/Configuracion_hall.jpg]]

En la siguiente anterior observamos el uso de los pines y la resistencia de pull up que se debe colocar entre la alimentación (Vcc) y la señal de salida. Este sensor es alimentado con la fuente de 5 voltios ya montada en el pin de alimentación, se conectó el pin de tierra a la tierra común del circuito y el pin de señal fue conecta a una de las entradas del canal de adquisición digital.

## Fotoresistencia

[[images/fotoresistencia.jpg|width=250px]]

## Potenciómetro

[[images/potenciometro.jpg|width=250px]]