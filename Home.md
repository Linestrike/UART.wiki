**UART**

El **UART** (Universal Asynchronous Receiver-Transmitter) es un protocolo de comunicación serial asíncrona que permite el intercambio de datos bit a bit entre dos dispositivos. La comunicación se logra mediante un bit de inicio que alerta al receptor, seguido por los bits de datos y uno o dos bits de parada que marcan el final de la transmisión del byte, de igual forma, se puede incluir un bit de paridad para detectar cualquier error.
La comunicación se realiza a través de solo dos líneas: TX (transmisión) y RX (recepción), más una conexión a tierra (GND) común.

Un aspecto a consideración, es la compatibilidad de voltajes. Muchos Arduino usan lógica de 5V, mientras que la Raspberry Pi usa 3.3V. Si conectamos directamente los componentes con voltajes diferentes, puede causar daño a los dispositivos con menor voltaje.

Para evitar esto, utilizamos adaptadores USB-UART (o conversores de nivel lógico). Los cuales facilitan la conexión serial a un puerto USB, y a su vez, adaptan de forma segura las señales de voltaje entre los diferentes niveles, permitiendo una comunicación segura y sin riesgos entre dispositivos como el Arduino y la Raspberry Pi.

**Materiales**

- Arduino Uno
- Raspberry Pi
- Cable de alimatacion de la Raspberry
- Cable de alimatacion dal Arduino

**Conexion**

La conexión es muy sencilla:

- Sen alimenta la Raspberry con su adaptador de corriente
- Se conecta el Arduino a un puerto USB de la Raspberry Pi usando un cable de alimentacion estandar

**Codigo de la Raspberry**

Este codido se ejecuta en Python desde la Raspberry para recibir los mensajes enviados por el Arduino a través del USB

Proporcionamos las herramientas necesarias para la comunicación serial en Python

`import serial`

Configuramos el puerto serial _/dev/ttyACM0_ a 9600 baudios, al definir _timeout=1_ el programa espera 1 segundo por dato

`ser = serial.Serial('/dev/ttyACM0', 9600, timeout=1)`

Limpiamos el buffer de entrada del puerto, asegurando que no haya datos viejos interfiriendo

`ser.reset_input_buffer()`

Creamos una lista vacía llamada mensajes para guardar todos los mensajes que reciba

`mensajes = []`

Esperamos los datos

`while True:`

Leemos, conviertimos a texto legible y lo muestramos en pantalla

         if ser.in_waiting > 0:
         line = ser.readline().decode('utf-8').strip()
         print(line)

Creamos un registro de todos los mensajes

         mensajes.append(line)
         if "Fin de transmisión" in line:
            print("Todos los mensajes recibidos.")

Detenemos el bucle

            break


**Codigo del Arduino**


Ejecutamos una sola vez al inicio del programa

`void setup() {`

Iniciamos la comunicación serial del Arduino a una velocidad de 9600 baudios
  `Serial.begin(9600);  `
`}`

Ejecutamos repetidamente 

`void loop() {`

Declaramos un arreglo de llamado _mensajes_, el cual contendra los mesajes que vamos a imprimir

     String mensajes[] = {

    "Mensaje 1: Hola Raspberry",

    "Mensaje 2: Soy ANTONIO",

    "Mensaje 3: Soy Omar",

    "Mensaje 4: Soy Josue",

    "Mensaje 5: esto es robotsito",

    "Mensaje 6: UART funcional",

    "Mensaje 7: Fin de transmisión"

    };

Este es un bucle _for _que se repite siete veces, en cada repetición, _i _toma un valor diferente (de 0 a 6), lo que permite acceder a cada mensaje del arreglo

  `for (int i = 0; i < 7; i++) {`

Añadimos automáticamente un salto de línea al final de cada mensaje

    Serial.println(mensajes[i]);
    delay(2000);  // Espera entre mensajes
    }

Una vez que el bucle _for _ha terminado de enviar todos los mensajes, entra en este _while(1)_ para evita que los mensajes se envíen una y otra vez

  `while (1); // para que no se repita`

  `}`

Mensajes mostrados en consola

![](https://drive.google.com/file/d/1KWrigjA0DvUknbVhjhlN5qfiFtMaj9cJ/view?usp=sharing)

