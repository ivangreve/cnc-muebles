# Software

| Paso | Programa | Qué hace |
| --- | --- | --- |
| 1. Diseñar el mueble | [FreeCAD](https://www.freecad.org) con el complemento [Woodworking](https://github.com/dprojects/Woodworking) | Mueble con medidas variables y lista de cortes |
| 2. Acomodar las piezas en la placa | Programa propio, a desarrollar | Aprovecha la placa y evita las prensas |
| 3. Generar el corte | Módulo CAM de FreeCAD | Recorrido de la fresa, simulación y archivo G-code para grbl |
| 4. Manejar la máquina | [gSender](https://github.com/Sienci-Labs/gsender) | Carga el archivo, lo muestra y lo envía por red |
| 5. Mover los motores | [grblHAL](https://github.com/grblHAL), en la placa controladora | Convierte el G-code en movimiento |

G-code es la lista de instrucciones que entiende la máquina: "andá a este punto, a esta velocidad".

## La controladora

Tiene que traer Ethernet, 4 salidas de motor, dos de ellas para el eje largo, y una entrada de fin de carrera para cada uno de esos dos motores. Así endereza el puente sola al buscar el cero.

La parada de emergencia **no depende del software**: es un circuito aparte.

## Dónde entra la IA

La IA arma el diseño, el despiece y el acomodo a partir de las medidas del pedido. El archivo de corte lo genera un programa con reglas fijas, no la IA escribiendo G-code a mano. Después se simula, y **una persona lo aprueba antes de cortar**.

## Orden recomendado

1. Diseñar y simular el armario completo en FreeCAD, sin máquina.
2. Automatizar el despiece y el acomodo en placa.
3. Mandar a cortar uno a un tercero con CNC y comparar las medidas.
4. Conectar la máquina propia.
