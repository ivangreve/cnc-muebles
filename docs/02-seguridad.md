# Seguridad

Léanlo completo antes de comprar, y otra vez antes de energizar. Ninguna de estas medidas elimina el riesgo por sí sola.

## Riesgos principales

| Riesgo | Qué prevé el diseño | Qué hacen ustedes |
| --- | --- | --- |
| Quedar atrapado por el puente | Cerco con puerta enclavada, bordes sensibles, paradas de emergencia | Nadie adentro del cerco con la máquina energizada |
| Corte con la fresa | Boca de aspiración con cepillo alrededor | Fresa detenida y energía cortada con candado antes de meter la mano |
| Pieza o fresa que sale volando | Prensas en el borde y cerco | Dejar puentes en las piezas chicas y usar fresas en buen estado |
| Descarga eléctrica | Tablero metálico con puesta a tierra | Todo lo de 220 V lo hace un electricista matriculado |
| Polvo de MDP y MDF | Aspiración en la fresa | Aspiradora apta para polvo fino, barbijo FFP2 o mejor, limpieza sin soplar |
| Incendio | Aspiración | No dejarla trabajando sola, vaciar el polvo, tener matafuego ABC a mano |
| Ruido | — | Protección auditiva |
| Piezas pesadas durante el armado | — | Mover vigas y puente entre varios, con apoyo firme |

## Reglas fijas

1. La parada de emergencia tiene que cortar la fuerza de los motores y de la fresa **por circuito, no por software**. El variador lleva entrada STO de dos canales.
2. La puerta se destraba cuando un detector confirma que la fresa paró. **Nunca por tiempo.**
3. Las protecciones no se puentean, ni siquiera para probar.
4. Después de una parada, la máquina no arranca sola: alguien tiene que rearmarla.
5. Nada de ropa suelta, pelo suelto, anillos ni guantes cerca de la fresa girando.
6. Para cambiar la fresa: llave general cortada con candado y un taco debajo del cabezal.
7. Chicos y mascotas, fuera del taller.
8. Prueben paradas, puertas y bordes todas las semanas, en el orden de la [puesta en marcha](04-puesta-en-marcha.md).

## La jaula es un modelo aparte, no un accesorio

Está en [modelos/jaula](../modelos/jaula) para poder ver la máquina limpia y fabricarla por separado. **La máquina no se energiza sin ella:** sus puertas forman parte del circuito de parada.

## El variador guarda energía

Después de cortar la corriente, los capacitores del variador siguen cargados varios minutos. Esperen el tiempo que diga su manual antes de abrir el tablero.
