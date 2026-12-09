# PLACA ARDUINO UNO

<p align="center">
<img src="https://github.com/Elrayoproplayerr/Cuaderno-Robotica/blob/442a97637e30869ebea8ee00c6dd925c190251d7/Pasos%20Previos/Imagenes/arduinounopines.png" />
</p>

Este reto consiste en conseguir que un led se encienda primero mientras el otro permanezca apagado y así sucesivamente.

<p align="center">
<img src="https://github.com/Elrayoproplayerr/Cuaderno-Robotica/blob/b0c452fa2bd8076c0d4a655e676510d10db24bcd/Pasos%20Previos/Imagenes/codigo.png" />
</p>

void setup(): se ejecuta una sola vez al iniciar el programa y configura los pines 13 y 12 como salidas.
void loop(): repite continuamente las instrucciones.
digitalWrite(13, HIGH): enciende el LED del pin 13.
digitalWrite(12, LOW): apaga el LED del pin 12
delay(1000): espera 1 segundo.

Después,el LED del pin 13 se apaga y el del pin 12 se enciende,y vuelve a esperar 1 segundo.

<p align="center">
<img src="https://github.com/Elrayoproplayerr/Cuaderno-Robotica/blob/204bfa3f6ec7c9244772b8a26c6dc0eca53b57f9/Pasos%20Previos/Imagenes/simulacion.png" />
</p>

<p align="center">
<img src="https://github.com/Elrayoproplayerr/Cuaderno-Robotica/blob/49e05701a90dfb24935629585f35197e44cc46b3/Pasos%20Previos/Imagenes/simulacion%202.png" />
</p>

## PULSADOR.

Este resto consiste en hacer que se encienda el led cuando presionemos el pulsador.

CODIGO:al principio del todo, he colocado las distintas variables que necesitaba para la práctica, siempre se ponen antes del void setup. Posteriormente, he puesto el void setup, declarando los pines de cada uno de los componentes. Después, el void loop, en el que lo primero que tenemos que poner es el digitalRead, para que esté todo el rato leyendo los valores del pulsador, y que lo meta en la variable pulsadorlectura. Para finalizar, colocamos dos if, uno que explica que, si el pulsador se encuentra en LOW, los diodos deben estar encendidos, y otro que es al revés. Después, ponemos nuestras correspondientes llaves y el programa está finalizado. Debemos empezar ya a tabular, que consiste en diferenciar qué parte del programa va con cual, insertando espacios.

<img width="394" height="398" alt="image" src="https://github.com/user-attachments/assets/c2f9a39b-7416-40ca-925a-f770debf2e78" />


MONTAJE:
  *Cables
  *Una resistencia
  *Un diodo LED
  *Un pulsador

El pulsador permite abrir o cerrar el circuito depende del tipo que sea. En este caso es pull UP, asique se cierra el circuito cuando se pulsa. Y mientras no se pulse, un muelle abre el circuito evitando la corriente.

<p align="center">
<img src="https://github.com/Elrayoproplayerr/Cuaderno-Robotica/blob/1a77581cbcee055d1efb2b58ba467d0c5fd0b68f/Pasos%20Previos/Imagenes/reto%202%20b.PNG" />
</p>

BOTON sin PULSAR.
<img width="466" height="512" alt="image" src="https://github.com/user-attachments/assets/1f601c1d-2f9f-4cc0-bfe4-688662d0779f" />



## POTENCIOMETRO MONITOR SERIE.

__int P2 = A2;__

__float valor = 0;__

__float deceroauno;
void setup() {
   Serial.begin(9600);
}__

__void loop() {
   valor = analogRead(P2);
   Serial.println(valor);
   delay(20);
}__


Este código de Arduino lee una señal analógica del pin A2 y muestra su valor en el Monitor Serie.
- int P2 = A2;: asigna el pin analógico A2 a la variable P2.
- float valor = 0;: crea una variable para guardar la lectura.
- float deceroauno;: declara una variable que no se utiliza.
- Serial.begin(9600);: inicia la comunicación con el ordenador.
- analogRead(P2);: lee el valor analógico del pin A2 (de 0 a 1023 en un Arduino Uno).
- Serial.println(valor);: muestra el valor leído.
- delay(20);: espera 20 milisegundos antes de repetir la lectura.


<img width="164" height="196" alt="image" src="https://github.com/user-attachments/assets/e3376831-3616-4fcb-866a-1c6a1ca2aa95" />




<p align="center">
<img src="https://github.com/Elrayoproplayerr/Cuaderno-Robotica/blob/9dda9911d654a0d1df97763e602d9eac481fc924/Pasos%20Previos/Imagenes/IMG-20261021-WA0002%20(1).jpg" width="650" height="650" />
</p>

|Video|
|---|
[![](https://img.youtube.com/vi/0cYxnLRgeP4/0.jpg)](https://www.youtube.com/watch?v=0cYxnLRgeP4)

|Resultado|
|---|
En el monitor serie de arduino empieza a verse los datos que detecta del potenciómetro conforme lo mueves:

<img width="180" height="107" alt="image" src="https://github.com/user-attachments/assets/b34cf35c-7391-4d62-8246-9cc8160c0b41" />



## ULTRASONIDO.


# Reto 4: Mapeado de datos del potenciómetro
Este reto se basa en el anterior, solo se implementará la función del mapeado en el código para transformar los datos del potenciómetro (0-1023) a otros.

## Montaje
Es el mismo montaje que en el "Reto 3". Solo cambia el programa y la ejecución de los datos.

| Desde el lado | Desde arriba |
|----------|----------|
|<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/dfcf4259c1a4c0d49a0ec1fb235f6d8ab0694669/Pasos%20Previos/Im%C3%A1genes/IMG-20261021-WA0001.jpg" />|<img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/dfcf4259c1a4c0d49a0ec1fb235f6d8ab0694669/Pasos%20Previos/Im%C3%A1genes/IMG-20261021-WA0002.jpg" />|


## Programa.
1-Variable int. Esta variable sirve solamente para declarar el pin en el que se encuentra el potenciómetro, de ahí en nombre Pin-pot, "Pinpot".
2-Variable float. Esta servirá para guardar el valor que esté dando el potenciómetro, de ahí "valorpot".
3-Variable float. Esta será la variable que se imprimirá en el monitor serie ya que aquí guardaremos el valor del potenciómetro mapeado, de ahí "mapeopot".
En el "setup" tenemos la declaración del puerto serie a unos baudios más que suficientes.

El "loop" se usará básicamente para transformar el valor delpotenciómetro y ponerlo en el monitor serie, vamos línea por línea para que se entienda mejor:

1-Guardamos en la variable "valorpot" lo que se mida en el pin de la variable "Pinpot". Me explico, guarda la posiciñon del potenciómetro (que está conectado al pin A0) en la variable "valorpot".
2-Guardamos en la variable "mapeopot" el mapeo de 0-1023 a 0-100 del valor que hemos metido antes en la variable "valorpot". Mapear algo es básicamente convertir unos valores en otros, en este caso convertimos valores entre 0 y 1023 a 0 y 100.   Si tenemos el valor 0 se convierte en 0, si tenemos el 1023 se convierte en el 100, y así con todos los números del medio.
3-Ahora solo imprimimos en pantalla el valor resultante del mapeo.
4-Hacemos un pequeño delay para que nos dé tiempo a leer lo que hay en pantalla.


<img width="288" height="227" alt="image" src="https://github.com/user-attachments/assets/843679f3-becd-4448-821f-30d8312eaf11" />

Resultado:
El resultado de esto es que conforme giramos el potenciómetro, va a ir saliendo en la pantalla los números desde 0 hasta 100 en vez de 0 a 1023.

## PWM
## Montaje:
En este montaje solo hay que añadir un diodo led y una resistencia al circuito de antes.

| Desde arriba | Desde el lado |
|----------|----------|
| <img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ae894c421a78f36938f3b33cbe189e15749efa7d/Pasos%20Previos/Im%C3%A1genes/montaje%20reto5.jpeg" /> | <img width="360" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ae894c421a78f36938f3b33cbe189e15749efa7d/Pasos%20Previos/Im%C3%A1genes/montaje%20reto%205%20a.jpeg" /> |


## Programa
1. int "Pinpot", esta declara, como en el programa anterior, el pin al que está conectado el potenciómetro.
2. int "Pinled", este, al igual que la anterior, declara el pin de un componente, pero en este caso es el de un led. Este led se debe encontrar en un pin digital especial, debe tener una virgulilla este pin, ya que estos pines tienen la característica de imitar pines analógicos. Y necesitamos esta función para poder modificar la intensidad de luz del diodo.
3. float "valorpot", esta tiene la misma función que en el reto anterior.
4. float "luminosidad", esta tiene la misma función que mapeopot en el reto anterior.

"setup":
1. Esteblecemos el pin del led en OUTPUT.
2. Ejecutamos el puerto serie.

 "loop":
1. Empezamos igual que en el reto anterior, metemos en "valorpot" lo que mide el pin del potenciómetro.
2. Mapeamos el valor del potenciómetro desde los valores suyos a los valores de 0 a 255 (los valores del diodo), y esto lo metemos en la variable de luminosidad.
3. Imprimimos en la pantalla el valor mapeado.
4. Activamos el pin del diodo con la intensidad del mapeo.
5. Un breve delay para poder leer la pantalla.



<img width="305" height="280" alt="image" src="https://github.com/user-attachments/assets/eb074dc2-cabb-42c4-a5b4-13af8421eaea" />


# Reto 6: Ultrasonidos-diodo

## Montaje

El montaje tiene dos circuitos, uno es el del ultrasonidos y el otro el del diodo.

Los ultrasonidos tiene 4 puertos: De positivo (5V), negativo (GND), trigger (Da la señal de emisión de sonido a los ultrasonidos) y echo (este pin habal con la placa y le dice el tiempo que ha tardado en volver los sonidos al componente). El trigger se conecta al pin 12 y el echo el el 13 (en este caso).

El diodo se conecta al pin nueve con una resistencia en serie.


<img width="1536" height="2048" alt="image" src="https://github.com/user-attachments/assets/37532323-4229-46a4-b84b-57dbb4580bff" />


# Reto 7: Ultrasonidos-distancia
Este reto debe de tener dos diodos que se vayan apagando y encendiendo según la distancia que marque el ultrasonido. Cuanto más cerca más luminosidad y cuanto más lejos menos luminosidad.


## Montaje
Este montaje es el mismo de antes solo que hemos añadido un diodo al circuito en el pin 10.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/7bae8ecf42b98c050ae1bfdcd334f86fdbedc277/Pasos%20Previos/Im%C3%A1genes/Montake%207.jpeg" />
</p>

## Programa
Este programa empieza similar al anterior, la biblioteca y las variables para el ultrasonidos, pero añadimos una más para controlar la luminosidad de los leds que la he llamade "led".

Diagrama de flujo explicativo:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto7.png" />
</p>

En el "setup" denominamos los pines de los diodos y el trigger como "OUTPUT" y el echo como "INPUT", igual que en el reto anterior.

Y por último, en el "loop", mapeamos los datos de los ultrasonidos (de 0cm-250cm) a los de los diodos (de 0-255), y metemos lo obtenido en la variable led. En este caso podríamos quitar el mapeo y asumir el error de esos 5 valores de diferencia, pero para hacerlo más profesional lo hemos hecho así. Después le adjudicamos a los leds el valor del mapeo y ponemos un breve delay.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/2050e962dcdce6569861bf43aeb6c1295ea283a4/Pasos%20Previos/Im%C3%A1genes/C%C3%B3digo%207.PNG" />
</p>

## Resultado
Conforme más se acerca la mano más se ilumina y biceversa.

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/L941nMJFVLo/0.jpg)](https://www.youtube.com/watch?v=L941nMJFVLo) |


# Reto 8: Ultrasonido-potenciómetro
Este reto es el mismo que el reto 6, pero ahora el límite al que se enciende el diodo se controla con un potenciómetro, se puede aumentar y disminuir.


## Montaje
El montaje es el mismo que en el anterior, pero ahora se le añade una línea más que tiene un potenciómetro, con GND, 5V y la patilla del medio al pin A0 (en este caso).

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ac9f1b17eb352230986d8af4ece8cb7a40ba5113/Pasos%20Previos/Im%C3%A1genes/Montaje8.jpeg" />
</p>

## Programa
Este programa es similar al del reto 6, pero se hace un mapeo del potenciómetro al límite del diodo.

Diagrama de flujo explicativo:

<p align="center">
<img alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/29d1190d585b26c62be0ca4db590b46484405a90/Pasos%20Previos/Im%C3%A1genes/DiagramaReto8.png" />
</p>

Empezamos con la biblioteca de los ultrasonidos, la variable "Ultrasonic" y las variables trigger y echo. Añado una variable "pot" para medir el potenciómetro y "límite" para modificar el límite de los diodos.

En el "setup" tenemos lo mismo que en el reto anterior. Denominar "OUTPUT" o "INPUT" los diodos y el trigger y echo del ultrasonidos.

Y en el "loop" empezamos midiendo el potenciómetro, que está en el pin A0. Y con esto medido, mapeamos el valor de esta variable, con valores de 0 a 1023, y lo transformamos en valores de 0 a 50, que son los centímetros que está midiendo el ultrasonidos. Y le ponemos 50 en vez de 250 por comodidad y no tener que levantarse y alejarse dos metros para hacer una prueba. Ahora, le ponemos el nuevo límite adjudicado al "if" que he explicado en el reto 6 y hará que se enciendan los diodos cuando traspase el límite que se haya puesto y se apagarán cuando no lo supere. Lo hemos hecho con 2 diodos porque lo teníamos así del reto anterior, pero solo se necesitaba uno.

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/ac9f1b17eb352230986d8af4ece8cb7a40ba5113/Pasos%20Previos/Im%C3%A1genes/codigo%208.PNG" />
</p>

## Resultado
En este vídeo podemos ver que juego con el límite moviendo el potenciómetro y luego voy hacercando la mano hasta que se encienden los diodos al altravesar el límite.

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/AflhOGCzDOw/0.jpg)](https://www.youtube.com/watch?v=AflhOGCzDOw) |


# Reto 9-SERVO MOTOR_BASICS
Este es el primer reto con el servomotor. Este reto servirá para entrarnos en su funcionamiento, uso y programación.

Un servomotor es un componente que se parece mucho a un motor normal. Pero tiene una clara diferencia, el giro. Un motor tiene un giro 360º y continuo (Puede girar indefiinidamente). Sin embargo, un servomotor, tiene un tope hasta cierto grado, se puede mover hasta cierta amplitud, en el caso de los que usaremos es de 180º.
En la programación también es distinto. En un motor le dices que se mueva, ya sea para adelante o para atrás. En un servo motor le dices que se ponga en una posición, desde 0º a 180º en mi caso, y el servo va a esa posición y cuando está en ella se para hasta nueva orden.

En este reto tendremos que hacer que cada segundo cambie de posición el servomotor, que pase de 0º a 90º y después a 180º, con un segundo entre paso y paso.

## Montaje
El montaje es muy sencillo, solo tiene un servomotor. El cual tiene un positivo y negativo y un puerto de control que va a un pin digital con virgulilla, ya que tiene que (digitalmente) controlar varios números.

<img width="782" height="478" alt="image" src="https://github.com/user-attachments/assets/c964a76b-f61c-47dd-a666-daa4b732a6b7" />

## Programa
Diagrama explicativo:

<p align="center">
<img width="800" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/318713310ce8a5918ab2399254c46d197909cc31/Pasos%20Previos/Im%C3%A1genes/Sin%20t%C3%ADtulo.png" />
</p>

El programa empieza con una librería para poder controlar el servomotor mucho más sencillo y rápido. Después creamos la variable de un servo y la llamamos servo para no confundirnos. En el "void setup" unimos al servo al pin 10 (este pin tiene virgulilla). En el "void loop" le escribimos al servo para que se ponga en la posición 0º, después de un delay de dos segundos, que se ponga en la posición 90º, y después de otra pausa de dos segundos que se ponga en la posición 180º y vuelta a empezar, después claramente de esperar dos segundos más.


## Codigo:

<img width="397" height="468" alt="image" src="https://github.com/user-attachments/assets/dc3a1611-4526-4a8a-98ef-77903075c1f0" />


## Resusltado
El resultado es que cada 2s cambia de posición a la siguiente:

| 0º | 90º | 180º |
|-----|-----|-----|
| <img width="300" height="500" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/d76ece21dc6149d8c0e7013e70545a00ec95ff49/Pasos%20Previos/Im%C3%A1genes/Servo%200%C2%BA.png" /> | <img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/d76ece21dc6149d8c0e7013e70545a00ec95ff49/Pasos%20Previos/Im%C3%A1genes/Servo%2090%20%C2%BA.png" /> | <img width="300" height="500" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/d76ece21dc6149d8c0e7013e70545a00ec95ff49/Pasos%20Previos/Im%C3%A1genes/Servo%20180%C2%BA.png" /> |



# Reto 10: Servomotor-Funcion"for"
Tendremos que hacer que un servo motor vaya girando grado a grado y cuando esté en su tope girar al otro lado y así sucesivamente. 


## Montaje
El montaje

<img width="782" height="478" alt="image" src="https://github.com/user-attachments/assets/c964a76b-f61c-47dd-a666-daa4b732a6b7" />

## Programa
Diagrama explicativo:

<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/8e4d23686dbda55224fb8d924bfba55b93677865/Pasos%20Previos/Im%C3%A1genes/reto%2010%20diagrama.png" />
</p>

Añadimos la biblioteca del servomotor y creamos la variable Servo. También hacemos una variable al pin en el que ponemos el servo por si queremos cambiarlo y otra para controlar el grado en el que se ponga el servo. En el "void setup" declaramos el pin del servo al servo. Y en el "void loop" implementamos una función nueva: El "for". El for es una función que permite hacer lo que le digamos si se cumple una condición y lo podemos parar cuando pase otra cosa iniciando el for cuando suceda otra cosa. En este caso hago un for, le digo que empieze cuando el grado sea 0, mientras su grado sea menos de 180 le sumará 1 al grado, pondrá el servo en los grados que tiene la int "Grado" y espera 20 milésimas. Cuando sea 180 el grado, el for terminará porque el grado no será menos que 180. Entonces está otro for para hacer justo lo contrario, ir poco a poco quitandole uno hasta que sea 0, pero estavez con 10 milisegundos de espera entre cada grado para notar un cambiode velocidad y ver que funciona bien. Entonces volverá al primer for para subirlo a 180 y así constantemente.


<p align="center">
<img width="300" height="420" alt="download" src="https://github.com/Alexus8650/Robotica-26-27-4ESO/blob/db3f24ae2a7ea1016e70a538b6173bf5295ac7ed/Pasos%20Previos/Im%C3%A1genes/Codigo%20reto%209.PNG" />
</p>

## Resultado

| Vídeo explicativo |
|----------|
| [![](https://img.youtube.com/vi/9JQs7IdC4Zs/0.jpg)](https://www.youtube.com/watch?v=9JQs7IdC4Zs) |


# Reto 11:

<img width="547" height="482" alt="image" src="https://github.com/user-attachments/assets/41c35128-b08a-4e95-896e-6a9ca0960178" />


<img width="346" height="318" alt="image" src="https://github.com/user-attachments/assets/5ba34444-ecfd-4e3b-89ed-e83ab15716dc" />

# Reto 12:












































































































































