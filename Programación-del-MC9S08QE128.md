## Processor Expert

Para programar este microprocesador se utilizó el programa CodeWarriors, específicamente se utilizó Processor Expert. Los módulos utilizados para este proyecto son los siguientes:

- AsynchroSerial: Se utilizó para la comunicación serial con el software de alto nivel.

- TimerInt: La interrupción generada cada 0.5 ms permitió un rápido envío de información a la capa de alto nivel.

- ADC: Este módulo permitió la lectura del potenciómetro.

- BitIO: Con este módulo se adquirió la información de ambos sensores digitales.

- InternalI2C: La comunicación I2C con el MPU6050 se realizó a través de este módulo.

Toda la configuración de estos módulos puede ser observada importando el proyecto situado en /DemoQE y el archivo principal del firmware se puede encontrar al final de esta página.

## Protocolo de comunicación

Ya que la información del ADC es de 12 bits, se necesitaba mas de un byte para poder enviarla por serial, por lo tanto se decidió separar los bits del ADC de la siguiente manera:

[[/images/protocolo.png]]

De esta forma, y decidiendo que los primeros bits de cada byte siempre serían 0, se utilizaron los dos bits restantes del byte 1 para colocar los bits de los sensores digitales.

Ya que contabamos con dos variables de 12 bits, necesitabamos al menos dos canales para enviar la información correctamente. También necesitabamos una cabecera para indicar al alto nivel cuando empezaba la trasmisión de datos. Con esto, el protocolo tomó la siguiente forma:

[[/images/protocolo2.png]]

## Archivos

En el siguiente enlace podrán encontrar el archivo principal del firmware y, en esa misma carpeta, podrán encontrar los archivos que contienen las funciones necesarias para su funcionamiento:

### [main.c](https://github.com/djav20/EC3882-Proyectos-2/blob/master/DemoQE/main.c)