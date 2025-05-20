UART

El UART (Universal Asynchronous Receiver-Transmitter) es un protocolo de comunicación serial asíncrona que permite el intercambio de datos bit a bit entre dos dispositivos. La comunicación se logra mediante un bit de inicio que alerta al receptor, seguido por los bits de datos y uno o dos bits de parada que marcan el final de la transmisión del byte, de igual forma, se puede incluir un bit de paridad para detectar cualquier error.
La comunicación se realiza a través de solo dos líneas: TX (transmisión) y RX (recepción), más una conexión a tierra (GND) común.

Un aspecto a consideración, es la compatibilidad de voltajes. Muchos Arduino usan lógica de 5V, mientras que la Raspberry Pi usa 3.3V. Si conectamos directamente los componentes con voltajes diferentes, puede causar daño a los dispositivos con menor voltaje.

Para evitar esto, utilizamos adaptadores USB-UART (o conversores de nivel lógico). Los cuales facilitan la conexión serial a un puerto USB, y a su vez, adaptan de forma segura las señales de voltaje entre los diferentes niveles, permitiendo una comunicación segura y sin riesgos entre dispositivos como el Arduino y la Raspberry Pi.

Materiales

- Arduino Uno
- Raspberry Pi
- Adaptador USB-UART
- Cables Jumper Macho-Hembra

Conexion