# Ensayos

Todos son **estimaciones por computadora o cuentas a mano**. Nadie construyó ni probó esta máquina. "Margen" es cuántas veces más carga aguanta la pieza antes de empezar a deformarse para siempre.

## Lo que falló en la máquina y se está corrigiendo

| Qué | Carga | Resultado | Pedido | Arreglo en curso |
| --- | --- | --- | --- | --- |
| Placa de esquina que frena el puente al final del recorrido | 3700 N por tope | **Falla: 0,38** | 1,5 | Placa más gruesa y límite de velocidad |
| Mesa, bamboleo | Vibra a unos 3,8 Hz | **Baila demasiado** | 10 Hz | Diagonales en los costados, adelante y atrás |
| Prensa de la placa | Tornillo M8 a 20 N·m | **Falla por poco: 1,45** | 1,5 | Menos apriete o prensa más alta |
| Pies sin anclar | 2000 N de los motores | **Sin margen** | — | Anclarlos al piso |

## Máquina: lo que dio bien, estimado

| Qué | Carga | Resultado | Pedido |
| --- | --- | --- | --- |
| Placa lateral del puente | 1000 N de costado | 5,9 | 3 |
| Placa del cabezal | 3390 N, fresa clavada | 4,4 | 1,5 |
| Placa superior del eje vertical | 3390 N | 3,6 | 1,5 |
| Placa del husillo | 500 N, fresa trabada | 12,8 | 2 |
| Placa de cambio de cabezal | 500 N, fresa trabada | 8,7 | 2 |
| Movimiento de la punta de la fresa | 150 N de corte | 0,26 a 0,29 mm | 0,3 mm. Entra justo |

Una persona de 90 kg apoyada en un travesaño dio 2,5 contra 2, pero el programa lo toma como estimación y no como aprobado.

## Jaula

| Qué | Carga | Resultado | Pedido |
| --- | --- | --- | --- |
| Base y anclajes | Una persona cae contra un poste, 2200 N a 1,3 m | 1,35 | 1,3 |
| Alguien colgado de la puerta | 80 kg en la punta | 2,93 | 2 |
| Poste | 2200 N a 1,3 m | 1,84, sin aprobar del todo. Cede 25 mm | 1,5 |
| Travesaño | 900 N | 2,79, sin aprobar del todo | 2 |

## Lo que no se puede saber sin probarlo

- Si los anclajes aguantan en el piso real. Cada uno puede recibir de 11 a 15 kN de tiro: lo confirma el proveedor.
- Si el policarbonato frena un pedazo de fresa.
- Cuánto vibra la máquina armada y cómo queda el canto.
