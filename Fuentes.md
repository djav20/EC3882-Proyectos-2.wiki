Para la creación del canal de adquisición de señales es necesario tener unas fuentes de alimentación básicas, estas fuentes serán usadas para la alimentación de los circuitos integrados usados más adelante como canal de adquisición y mecanismo de protección con la plataforma DEMOQE.

En este proyecto usamos dos fuentes reguladas las cuales están protegidas por un diodo schottky, una de las fuentes regula 5 voltios y es usada para las alimentaciones de los canales de adquisición, la otra fuente regula 3 voltios y es usada en la alimentación de uno de los sensores. 

A continuación veremos una breve descripción de los componentes usados.

# **Componentes**

* ## Diodo Schottky
El diodo schottky 1N5819 nos sirve de protección en caso de aplicar un voltaje negativo a la entrada de los reguladores, de esta manera en caso de un descuido evitamos el daño de los equipos, además nos permite regular la corriente máxima de entrada a 1 A para evitar excesos de potencia. 

Para mas información acerca del diodo revisar el datasheed en el siguiente link [Datasheet 1N5819](https://www.diodes.com/assets/Datasheets/ds23001.pdf)

* ## Fuente regulada de 5 Voltios
Para la implementación de esta fuente usamos el circuito integrado LM2940-5, con el tipo de encapsulado que se puede observar a continuación:

[[/images/Dibujo_empaquetado1.jpg]]

El LM2940-5 es un regulador de la familia LM2940-N fabricado por Texas Instrument, los cuales puede generar una salida de hasta 1 A con una caída de 0.5 V. Para el modelo LM2940-5 la salida es fija de 5 V para más información pueden revisar el datasheed en el siguiente link [Datasheet LM2940-N](http://www.ti.com/lit/ds/symlink/lm2940c.pdf)

En la siguiente imagen tenemos el diagrama del montaje de la familia LM2940, los calores de los condensadores usados son de 10 uF y en el lugar del otro capacitor colocamos dos capacitores en paralelo, uno electrolítico y uno cerámico con el fin mejorar la señal de salida.
[[/images/Configuracion_LM2940.jpg]]

* ## Fuente regulada de 3 Voltios
Para la implementación de esta fuente usamos el circuito integrado LM317. El circuito integrado LM317 es un regulador de voltaje positivo ajustable fabricado por Texas Instrument, capaz de suministrar 1.5 A entre un rango de 1.25 V a 37 V, tiene una regulación de línea del 0.01%y una regulación de carga de 0.1%, incluye un limitador de corriente, y protección de sobrecalentamiento térmico.

En la siguiente imagen podremos ver el empaquetado del circuito integrado y su circuito de configuración, para el cual usamos capacitores electrolíticos y resistencias cuyos valores son:

  | Componente |    Valor   |
  | ---------- | ----------:|
  |     C1     |    10uF    |
  |     C2     |    10uF    |
  |     R1     |   350 ohm  |
  |     R2     |   240 ohm  |

[[/images/Configuracion_LM317.png]]
Para ver más información acerca del LM317 puede ingresar al siguiente link [Datasheed LM317](http://www.ti.com/lit/ds/symlink/lm317.pdf)

# **Montaje del circuito**
En la siguiente imagen podemos observar el montaje completo del circuito y los voltajes de salida obtenidos en la simulación de Multisim, tenemos que el diodo led y la resistencia de 330 ohms que le sirve de protección son solo para corroborar el buen funcionamiento del regulador de 5 voltios en el montaje real.

[[/images/Montaje_reguladores.png]]

El montaje físico fue realizado en un protoboard, el cable amarillo es la salida de 3 voltios y el naranja la salida de 5 voltios.

[[/images/Montaje_reguladores_proto.png]]