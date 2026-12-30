# Especificaciones

Valores provisorios, hasta que termine la revisión del diseño.

| Dato | Valor |
| --- | --- |
| Material para el que se diseñó | Melamina sobre MDP o MDF de 18 mm, y fibrofácil fino |
| Placa máxima | 2750 x 1830 mm. Los 40 mm de cada borde quedan para las 11 prensas |
| Recorrido a lo ancho (X) | 1850 mm |
| Recorrido a lo largo (Y) | 2783 mm |
| Recorrido vertical (Z) | 170 mm |
| Espacio que ocupa la máquina sola | 2,5 x 3,4 m |
| Espacio con la jaula | 3,8 x 5,2 m, más 3 m adelante para entrar las placas y 1 m atrás para abrir el tablero |
| Peso de la máquina | Unos 715 kg con el pie del tablero, sin la jaula |
| Peso de la jaula | Unos 515 kg |
| Motor de la fresa | 2,2 kW, con variador de entrada monofásica 220 V |
| Estructura | Perfiles de aluminio atornillados, sin soldadura |
| Placas de unión | Acero cortado por láser |
| Movimiento X e Y | Cremallera y piñón, sobre guías lineales |
| Movimiento Z | Tornillo de bolas, motor con freno |
| Cabezal | Sobre placa intercambiable: 2 pernos guía y 4 tornillos M8 |
| Piezas impresas en 3D | Boca de aspiración, guía de manguera y clips de cable, en PETG |

## Lo que se calculó

- **Rigidez de la viga del puente:** cede unos 0,07 mm con 150 N de fuerza de corte. Es un cálculo a mano que no incluye guías, placas ni uniones. En la punta de la fresa va a ser más.
- **Una persona de 90 kg apoyada en un travesaño:** margen estimado de 2,6. No quedó como aprobado. La mesa no es para subirse.
- **Choques:** se probó cada eje en unas 13 posiciones. La fresa solo toca la base de sacrificio, 4 mm, a propósito.

## Qué no hace

- No pega tapacantos. Hace falta una pegadora de cantos aparte.
- No lleva láser. Un láser abierto es un peligro para la vista, y con aserrín alrededor, de incendio.
- No corta metal.
