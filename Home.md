UART

El UART (Universal Asynchronous Receiver-Transmitter) es un protocolo de comunicación serial asíncrona que permite el intercambio de datos bit a bit entre dos dispositivos. La comunicación se logra mediante un bit de inicio que alerta al receptor, seguido por los bits de datos y uno o dos bits de parada que marcan el final de la transmisión del byte, de igual forma, se puede incluir un bit de paridad para detectar cualquier error.
La comunicación se realiza a través de solo dos líneas: TX (transmisión) y RX (recepción), más una conexión a tierra (GND) común.

Un aspecto a consideración, es la compatibilidad de voltajes. Muchos Arduino usan lógica de 5V, mientras que la Raspberry Pi usa 3.3V. Si conectamos directamente los componentes con voltajes diferentes, puede causar daño a los dispositivos con menor voltaje.

Para evitar esto, utilizamos adaptadores USB-UART (o conversores de nivel lógico). Los cuales facilitan la conexión serial a un puerto USB, y a su vez, adaptan de forma segura las señales de voltaje entre los diferentes niveles, permitiendo una comunicación segura y sin riesgos entre dispositivos como el Arduino y la Raspberry Pi.

Materiales

- Arduino Uno
- Raspberry Pi
- Cable de alimatacion de la Raspberry
- Cable de alimatacion dal Arduino

Conexion

La conexión es muy sencilla:

- Sen alimenta la Raspberry con su adaptador de corriente
- Se conecta el Arduino a un puerto USB de la Raspberry Pi usando un cable de alimentacion estandar

Codigo de la Raspberry

Este codido se ejecuta en Python desde la Raspberry para recibir los mensajes enviados por el Arduino a través del USB

Importación de la librería

`import serial`

Esta proporciona las herramientas necesarias para la comunicación serial en Python

Configuración del puerto serie

`ser = serial.Serial('/dev/ttyACM0', 9600, timeout=1)`

Se configura el puerto serial _/dev/ttyACM0_ a 9600 baudios, al definir _timeout=1_ el programa espera 1 segundo por dato



ser.reset_input_buffer()

mensajes = []

while True:
    if ser.in_waiting > 0:
        line = ser.readline().decode('utf-8').strip()
        print(line)
        mensajes.append(line)
        if "Fin de transmisión" in line:
            print("Todos los mensajes recibidos.")
            break

Codigo del Arduino



void setup() {
  Serial.begin(9600);  
}

void loop() {
  String mensajes[] = {
    "Mensaje 1: Hola Raspberry",
    "Mensaje 2: Soy ANTONIO",
    "Mensaje 3: Soy Omar",
    "Mensaje 4: Soy Josue",
    "Mensaje 5: esto es robotsito",
    "Mensaje 6: UART funcional",
    "Mensaje 7: Fin de transmisión"
  };

  for (int i = 0; i < 7; i++) {
    Serial.println(mensajes[i]);
    delay(2000);  // Espera entre mensajes
  }

  while (1); // para que no se repita
}
