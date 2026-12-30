# Ensayos

Todos son **estimaciones por computadora o cuentas a mano**. Nadie construyó ni probó esta máquina. "Margen" es cuántas veces más carga aguanta la pieza antes de empezar a deformarse para siempre.

## Máquina: resistencia

| Qué | Carga | Margen | Pedido |
| --- | --- | --- | --- |
| Placa de esquina, si el puente pega en un solo tope a 10 m/min | 5500 N | 1,77 | 1,5 |
| Placa lateral del puente en ese golpe | 5500 N y la inercia | 8,7 | 1,5 |
| Placa lateral del puente al frenar de costado | 500 N de costado y el peso | 5,9 | 3 |
| Prensa de la placa, apretada a 10 N·m | 1613 N sobre la placa | 2,9 | 1,5 |
| Placa del cabezal, fresa clavada | 3390 N | 4,4 | 1,5 |
| Placa superior del eje vertical, fresa clavada | 3390 N | 3,5 | 1,5 |
| Placa del husillo, fresa trabada | 500 N | 12,9 | 2 |
| Placa de cambio de cabezal, fresa trabada | 500 N | 8,7 | 2 |
| Soporte del borde sensible del cabezal | 150 N | 2,2 | 1,5 |
| Una persona de 94 kg apoyada en un travesaño | 920 N | 2,5, **solo estimado, no aprobado** | 2 |

Los tornillos M8 con tuerca T van a **10 N·m**. A 15 N·m, en el peor caso, la ranura del perfil puede fallar.

## Máquina: rigidez

| Qué | Antes de reforzar | Ahora |
| --- | --- | --- |
| Vibración más baja de la mesa | 3,8 Hz | 10 Hz. **Justo en el mínimo que buscábamos**; con uniones flojas baja a 9 |
| Bamboleo con 400 N a lo largo | 1,1 mm | 0,08 mm |
| Bamboleo con 1000 N de costado | 2,1 mm | 0,4 mm |
| Punta de la fresa con 150 N de corte | 0,26 a 0,29 mm | 0,17 a 0,22 mm |

Por eso importa revisar el apriete de las uniones todos los meses.

## Máquina: trabajando

| Qué | Resultado |
| --- | --- |
| Empuje de los motores al cortar | De 3 a 5 veces lo necesario |
| Distancia de frenado con rampa | 6 mm a 5 m/min y 28 mm a 15 m/min |
| Freno del eje vertical | 11 veces el peso del cabezal |
| Motor de la fresa, 10 mm de profundidad a 5000 mm/min | Usa 454 W con fresa nueva y 911 W gastada, de 1650 disponibles |
| Consumo total | Unos 18 A cortando y hasta 35 A en el peor caso. Se calculó con la aspiradora de 1,5 kW; la de 2,2 kW suma unos 4 A |

## Jaula

| Qué | Carga | Margen | Pedido |
| --- | --- | --- | --- |
| Base y anclajes | Una persona cae contra un poste, 2200 N a 1,3 m | 1,35 | 1,3 |
| Alguien colgado de la puerta | 80 kg en la punta | 2,9 | 2 |
| Poste | 2200 N a 1,3 m | 1,8, solo estimado. Cede 25 mm | 1,5 |
| Travesaño | 900 N | 2,8, solo estimado | 2 |

## Lo que no se puede saber sin construirla

- La rigidez y la escuadra reales, y si vibra al cortar.
- Cuánto tarda de verdad en parar.
- Si los pies y los anclajes aguantan en el piso real. Los pies tienen que resistir 2500 N de costado entre los seis.
- Si el policarbonato frena un pedazo de fresa.
- Choques con dos o tres ejes moviéndose a la vez: el programa no pudo dar una respuesta exacta.
