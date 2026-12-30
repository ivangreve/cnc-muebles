# Puesta en marcha y calibración

Es un resumen. El detalle está en los últimos pasos de la máquina, en el [armado](07-armado.md).

Háganlo entre dos: una persona maneja y la otra queda junto a una parada de emergencia, afuera del cerco.

## 1. Antes de mover nada

- [ ] El electricista terminó y midió la puesta a tierra.
- [ ] Sin fresa colocada.
- [ ] Las 4 paradas de la mesa hacen caer el relé de seguridad. Se prueban **con todo quieto y el movimiento bloqueado**, nunca desde adentro con el puente andando.
- [ ] La parada de la botonera, afuera, corta la energía de motores y husillo.
- [ ] Abrir la puerta del cerco detiene la máquina.
- [ ] Cada borde sensible detiene el puente. Se prueba con un bloque de espuma, desde afuera.
- [ ] Después de cada parada, la máquina no arranca hasta rearmarla.

Si algo falla, se corta la energía y no se sigue.

## 2. Primer movimiento

1. Velocidad y aceleración al 10 %.
2. Mover cada eje 10 mm. Verificar el sentido.
3. En el eje largo, los dos motores tienen que empujar para el mismo lado. Si uno va al revés, el puente se tuerce: parar de inmediato.
4. Probar a mano cada sensor de fin de carrera y ver que el controlador lo detecte.
5. Recién ahí, buscar el cero de cada eje.

## 3. Pasos por milímetro

1. Pedir un movimiento largo, por ejemplo 1000 mm.
2. Medir lo que se movió de verdad.
3. Calcular: `pasos nuevos = pasos actuales x distancia pedida / distancia medida`.
4. Repetir hasta que el error sea menor a 0,2 mm por metro.

## 4. Escuadra del puente

1. Marcar un rectángulo de 1800 x 2400 mm.
2. Medir las dos diagonales. Las dos tienen que dar 3000 mm.
3. Si difieren más de 0,5 mm, corregir el desfase entre los dos motores del eje largo y repetir.

## 5. Husillo a plomo

Con la energía cortada y bloqueada, fijar un comparador al husillo y girarlo **a mano** en un círculo de unos 200 mm sobre la mesa. Corregir con suplementos hasta que la diferencia sea menor a 0,1 mm.

## 6. Primera fresa

1. Aplanar la base de sacrificio con pasadas de 0,5 mm como máximo.
2. En un recorte, cortar un cuadrado de 500 x 500 mm.
3. Medirlo y corregir el diámetro real de la fresa en el programa.

## Parámetros para empezar en melamina de 18 mm

Son un punto de partida prudente. Manda lo que indique el fabricante de la fresa.

| Dato | Valor inicial |
| --- | --- |
| Fresa | Compresión de 6 mm, metal duro, 2 filos |
| Vueltas | 18000 rpm |
| Avance | 3000 mm/min |
| Pasadas | Dos. La primera de 10 mm, para que la fresa de compresión pase su tramo de corte ascendente |
| Entrada | En rampa, nunca en picada |

Si el canto sale quemado, el avance es bajo para esas vueltas. Si vibra o se frena, bajen la profundidad.

No pasen de 5000 mm/min con dos pasadas, y cambien la fresa antes de que se gaste: gastada, hace más del doble de fuerza. Los 3000 mm/min son para empezar. Para producir conviene subir, porque muy lento calienta el canto.

## Límites de velocidad

| Eje | Movimiento rápido | Aceleración |
| --- | --- | --- |
| Largo y ancho | 10 m/min | 1 m/s² |
| Vertical | 3 m/min | 0,5 m/s² |
