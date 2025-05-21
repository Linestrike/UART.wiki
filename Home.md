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

**Metodología**

La implementación de la comunicación serial UART entre el Arduino y la Raspberry Pi se llevó a cabo siguiendo una serie de pasos sistemáticos, asegurando la correcta configuración y verificación de cada componente involucrado.

1. Preparación de Hardware
- Alimentación de la Raspberry Pi: Se conectó la Raspberry Pi a su fuente de alimentación dedicada para asegurar su correcto funcionamiento.
- Conexión Arduino-Raspberry Pi: El Arduino se conectó directamente a un puerto USB de la Raspberry Pi utilizando un cable USB estándar (Tipo A a Tipo B). Esta conexión proporcionó tanto alimentación al Arduino como la interfaz serial virtual necesaria para la comunicación.

2. Desarrollo del Código del Emisor (Arduino)
- Inicialización Serial: En la función _setup()_, se configuró el puerto serial del Arduino a un baud rate de 9600 bps utilizando _Serial.begin(9600)_.
- Definición de Mensajes: Se creó un arreglo de tipo _String (mensajes[])_ para almacenar los siete mensajes predefinidos a transmitir, incluyendo el mensaje "Fin de transmisión" como señal de finalización.
- Bucle de Transmisión: Dentro de la función _loop()_, se implementó un bucle _for_ para iterar a través del arreglo _mensajes_.
- Envío de Mensajes: En cada iteración del bucle, Serial.println() se utilizó para enviar cada mensaje individualmente a través del puerto serial, añadiendo un salto de línea al final de cada uno.
- Pausa entre Mensajes: Se insertó un _delay(2000)_ (2 segundos) después de cada envío para dar tiempo suficiente a la Raspberry Pi para procesar cada mensaje.
- Finalización de la Transmisión: Después de enviar todos los mensajes, se añadió un while(1); para detener la ejecución del _loop()_ y evitar la retransmisión continua de los mensajes.
- Carga del Código: El código fue compilado y cargado al Arduino utilizando el IDE de Arduino.

3. Desarrollo del Código del Receptor (Raspberry Pi)
- Identificación del Puerto Serial: Se verificó el nombre del puerto serial virtual asignado al Arduino en la Raspberry Pi (típicamente /dev/ttyACM0 o /dev/ttyUSB0) utilizando comandos como ls /dev/tty*.
- Instalación de pyserial: Se aseguró que la librería pyserial estuviera instalada en la Raspberry Pi (pip install pyserial).
- Configuración del Puerto Serial: En el script de Python, se configuró la comunicación serial utilizando serial.Serial(), especificando el puerto identificado, el baud rate de 9600 bps y un timeout de 1 segundo.
- Limpieza del Buffer: Se utilizó ser.reset_input_buffer() para limpiar cualquier dato residual en el buffer de entrada antes de iniciar la recepción.
- Bucle de Recepción: Se implementó un bucle while True para escuchar continuamente el puerto serial.
- Lectura y Decodificación: Dentro del bucle, se utilizó ser.readline().decode('utf-8').strip() para leer las líneas de datos entrantes, decodificarlas de bytes a texto y eliminar caracteres de espacio/salto de línea.
- Impresión y Almacenamiento: Cada mensaje recibido se imprimió en la consola de la Raspberry Pi y se almacenó en una lista (mensajes).
- Detección de Fin de Transmisión: Se incluyó una condición para detectar el mensaje "Fin de transmisión", lo que indicaba el final de la serie de mensajes y provocaba la salida del bucle de recepción.
- Ejecución del Script: El script de Python se ejecutó en la Raspberry Pi desde la terminal.

4. Verificación y Recopilación de Resultados
- Observación de la Salida: Se monitoreó la consola de la Raspberry Pi para observar la impresión de los siete mensajes enviados por el Arduino.
- Confirmación de Recepción: Se verificó que todos los mensajes se recibieran en el orden correcto y que el script finalizara adecuadamente al detectar el mensaje de "Fin de transmisión".
- Captura de Evidencia: Se tomaron capturas de pantalla de la salida de la terminal de la Raspberry Pi como evidencia de la correcta funcionalidad del sistema.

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

**Conclusión**

La práctica de comunicación UART entre el Arduino y la Raspberry Pi demostró exitosamente la capacidad de establecer un enlace serial robusto y funcional entre ambos microcontroladores. Se verificó que el Arduino, configurado como emisor, transmitió correctamente los siete mensajes predefinidos, incluyendo la señal de "Fin de transmisión".

Por su parte, la Raspberry Pi, actuando como receptor, fue capaz de capturar, decodificar e imprimir en su terminal cada uno de los mensajes enviados, confirmando la integridad de los datos y la correcta sincronización de la comunicación a 9600 baudios. La utilización del puerto USB de la Raspberry Pi para la conexión con el Arduino simplificó enormemente el proceso, eliminando la necesidad de adaptadores de nivel de voltaje externos y aprovechando la funcionalidad de puerto serie virtual que ofrece esta configuración.

En resumen, esta actividad no solo validó los principios teóricos de la comunicación UART, sino que también proporcionó una metodología práctica y eficiente para la interconexión de dispositivos con diferentes arquitecturas, abriendo la puerta a futuras aplicaciones y proyectos que requieran intercambio de datos serial entre plataformas como Arduino y Raspberry Pi.
