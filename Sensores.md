## MPU6050

[[images/mpu.png|width=220px]]

Este sensor es un giroscopio y acelerómetro cuya data es obtenida mediante I2C. Para este proyectó solo se utilizaron los ejes del acelerómetro para obtener el ángulo del sensor, específicamente el ángulo "roll". A continuación una ilustración de los ángulos que se pueden medir con este sensor:

[[images/roll.png]]

Para poder utilizar este sensor nos bastó con conectar los cuatro primeros pines que se ven en la primera imagen, donde VCC se conectó a un fuente de 3V, GND se conectó a la tierra del circuito, y SCL y SDA son los pines que se utilizan para la comunicación I2C.

En nuestor proyecto, este sensor se colocó en una estructura de madera, simulando un volante con el que se conduciría dentro de nuestro videojuego.

A continuación las especificaciones eléctricas del sensor:

[[Datasheet MPU6050|https://store.invensense.com/datasheets/invensense/MPU-6050_DataSheet_V3%204.pdf]]

Y la configuración y utilidad de los registros:

[[Registros MPU6050|https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf]]


## Sensor de efecto Hall

[[images/hall.jpg|width=250px]]

## Fotoresistencia

[[images/fotoresistencia.jpg|width=250px]]

## Potenciómetro

[[images/potenciometro.jpg|width=250px]]