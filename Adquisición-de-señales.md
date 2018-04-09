El canal de adquisición usado en el proyecto consta de dos canales para recibir señales analógicas y dos canales de señales digitales, para ello usamos una par de circuitos integrados como aisladores y un diodo zener en cada canal como protección contra sobre voltaje.

# Componentes

* ## Diodo BZX55C
La función de este diodo es de protección para la entrada del DEMOQE, por lo que limitamos el voltaje de entrada a 3 voltios y así evitamos los sobre voltajes en caso de cualquier error o malfuncionamiento.

Para más información del diodo puede revisar el siguiente link [Datasheet BZX55C](http://www.alldatasheet.com/datasheet-pdf/pdf/26325/VISHAY/BZX55C.html)

* ## Canal analógico usando LM324
El circuito integrado LM324 consiste en 4 amplificadores operacionales independientes de alta ganancia y compensados, diseñados para trabajar con single supply con un gran rango de voltajes.En la siguiente imagen podemos observar el uso de cada pin.

[[/images/LM324.jpg]]

El uso dado a estos amplificadores es de un buffer que nos permita aislar la entrada del sensor con alta impedancia y será alimentado single supply con 5 voltios junto con un capacitor en paralelo para eliminar el ruido que nos pueda agregar la fuente de alimentación en el sensor.

En la salida del buffer tendremos un divisor de tensión con unas resistencias de 15k ohm y 22k ohm para bajar el voltaje a un rango entre 0 y 3 voltios, seguido de una resistencia de 220 ohm con el diodo BZX55C que estará conectado en paralelo como protección con la entrada del DEMOQE.

Para más información de este circuito integrado puede revisar el siguiente link [Datasheet LM324](http://www.alldatasheet.com/datasheet-pdf/pdf/27201/TI/LM324.html)

* ## Canal digital usando SN74LS04N
El circuito integrado SN74LS04N es un inversor lógico, para ver todas sus características revise el siguiente link [Datasheet SN74LS04N](http://www.alldatasheet.com/datasheet-pdf/pdf/27356/TI/SN74LS04N.html). En la siguiente imagen podemos ver el uso de cada pin.

[[/images/SN74LS04N.jpg]]

El uso de estos inversores lógicos es el de aislamiento, en nuestro caso se conectaron dos inversores en serie para no negar la señal lógica que estamos recibiendo de los sensores y a la salida conectamos un divisor un divisor de tensión con unas resistencias de 15k ohm y 22k ohm para bajar el voltaje a un rango entre 0 y 3 voltios, seguido de una resistencia de 220 ohm con el diodo BZX55C que estará conectado en paralelo como protección con la entrada del DEMOQE.

Para la alimentación del circuito integrado se realizó single supply con un capacitor en paralelo para evitar el ruido que la fuente de alimentación pueda introducir a la señal del sensor.

# Montaje del circuito
Usando los componentes ya mencionados los conectamos como se muestra en la captura de la simulación de Multisim junto con los voltajes de salida obtenidos. (Nota en el caso de los inversores, Multisim no tenía el componente exacto, en circuito integrado usado se alimentó de igual manera que el LM324)

[[/images/Montaje_canales.png]]

Nótese que en la simulación se usó un voltaje de entrada de 8 voltios, para sobre dimensionar el voltaje de entrada y vemos como tenemos salidas de voltajes menores a 3 voltios por lo que son aptas para la entrada del DEMOQE, en la realidad los voltajes obtenidos no son de igual magnitud por lo que se tuvo que realizar ajustes en el software y en el caso del canal de adquisición digital, el voltaje obtenido era suficiente para ser reconocido como “1” y “0” lógico sin confusiones.

En la siguiente imagen podemos obaservar el montaje realizado en el protoboard

[[/images/Motaje_canal.proto.png]]

# Conexiones con el módulo DEMOQE

Para la conexiones con la plataforma DEMOQE conectamos el cable con los pines al protoboard como se muestra en la siguiente imagen, notese que el conector esta al reves que como se muestra en diagrama de los pines (imagen de la derecha), por lo tanto el pin 1 corresponde al pin de la esquina inferior derecha.

[[/images/Protoboard.png]]
[[/images/configuracion_pines_demoqe.png]]