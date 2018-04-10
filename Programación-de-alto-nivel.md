## Esquema general

El esquema general de comunicación e interfaz alto nivel es el siguiente:

[[/images/esquemaalto.png|width=700px]]

Como podemos observar, tenemos una comunicación serial entre el DEMOQE128 y la computadora que corre el servidor web / lectura de serial. A través de Wi-Fi se puede acceder al servidor web y se podrán ver la interfaz del juego y la interfaz del teléfono.

Al leer los canales enviados por comunicación serial, decodificamos el protocolo de comunicación y obtuvimos los valores que deseabamos. Estos valores se transmitían al cliente a través de WebSockets y este realizaba la respectiva acción en base a estas.

## Node.js

[[/images/nodejs.png|width=200px]]

Para la programación de alto nivel se utilizó el framework Node.js, que permite trabajar con JavaScript fuera de un navegador. Con este framework y ciertos módulos de NPM se logró implementar un servidor web que corría el juego al entrar al servidor a través de un navegador.

### Módulos NPM:

- Express: Crea el servidor web y se encarga de manejar las rutas.
- Path: Une rutas (de peticiones GET en este caso) con texto.
- Socket.io: Permite la comunicación entre el cliente y el servidor web.
- SerialPort: Permite leer el puerto serial de la computadora.
- NanoTimer: Realiza interrupciones más rapidas de lo que las funciones comunes de JavaScript permiten. Estas se utilizaron para leer el serial a una alta velocidad.

## P5.js

[[/images/p5.png|width=100px]]

Es una librería para pintar de manera sencilla sobre el canvas de un navegador web. Esta librería es la adaptación de Processing a JavaScript y navegadores web.
Con ella se implementaron todas las animaciones de nuestro proyecto. Además, utilizando vectores de esta misma librería se realizaron las físicas correspondientes al frenado y aceleración del automóvil.

## Filtro digital

Aprovechando la rápida velocidad de transmisión que utilizamos, se logró obtener una mejor respuesta aplicando un promedio de los valores leídos. Por ejemplo, para obtener el valor del potenciómetro se tomaron N cantidad de valores y se calculó su promedio. Este tipo de promedio se considera un filtro ya que si existe un valor fuera de lugar, como un pico en el valor del potenciómetro, este método lo atenuará siempre y cuando N tenga el valor adecuado.

Nuestro filtro es de N = 25, y se implementó con un condicional, donde filterCounter es un contador y filterSum es la suma de todos los valores leídos previamente.

```javascript
  if(++filterCounter == 25){
    filterSum /= 25;
  }
```

## Archivo

Los archivos principales que contienen el código de lo previamente explicado son los siguientes:

### [Servidor](https://github.com/djav20/EC3882-Proyectos-2/blob/master/Juego%20automovil/server.js)

### [Cliente Juego](https://github.com/djav20/EC3882-Proyectos-2/blob/master/Juego%20automovil/public/assets/js/game/client.js)

### [Cliente Teléfono](https://github.com/djav20/EC3882-Proyectos-2/blob/master/Juego%20automovil/public/assets/js/phone/phone.js)