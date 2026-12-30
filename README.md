# CNC router para muebles a medida

Fresadora CNC de puente para cortar **placas enteras de melamina** (hasta 2750 x 1830 mm), pensada para fabricar muebles a medida todos los días en un taller chico con **220 V monofásica**.

![Vista general de la máquina](imagenes/maquina.png)

> [!WARNING]
> **Diseño en revisión: todavía no compres ni mandes a cortar nada.** Se están haciendo mejoras de seguridad y ensayos, y las medidas pueden cambiar. Esta máquina no fue construida ni ensayada: los resultados son estimaciones hechas por computadora. Antes de fabricarla y de usarla, tiene que revisarla una persona calificada. La instalación eléctrica la hace un electricista matriculado.

## Ver el modelo en 3D

GitHub deja girar estos modelos con el mouse:

- **[La máquina](modelos/maquina/maquina.stl)**
- **[La jaula de seguridad](modelos/jaula/jaula.stl)**

| Vistas de la máquina | La jaula |
| --- | --- |
| ![Frente, costado, arriba y atrás](imagenes/maquina_vistas.png) | ![Jaula de seguridad](imagenes/jaula.png) |

La jaula es un modelo aparte, pero **la máquina no se prende sin ella**.

## Por dónde empezar

| Si querés… | Abrí |
| --- | --- |
| Entender cómo es la máquina | [Especificaciones](docs/01-especificaciones.md) |
| Conocer los riesgos y las reglas de uso | [Seguridad](docs/02-seguridad.md) |
| Ver en qué orden se fabrica | [Hoja de ruta](docs/03-hoja-de-ruta.md) |
| Saber qué hay que comprar | [Lista de compras](docs/06-compras.md) |
| Armarla pieza por pieza | [Armado paso a paso](docs/07-armado.md) |
| Ponerla en marcha y calibrarla | [Puesta en marcha](docs/04-puesta-en-marcha.md) |
| Saber qué programas se usan | [Software](docs/09-software.md) |
| Pasar de un mueble a un archivo de corte | [Del mueble al corte](docs/05-del-mueble-al-corte.md) |
| Ver qué se ensayó y qué falló | [Ensayos](docs/08-ensayos.md) |
| Que una IA los guíe durante el armado | [Guía con IA](ia/COMO-USARLA.md) |
| Bajar modelos, planos láser y piezas para imprimir | [Modelos](modelos/README.md) |

## Falta

- Corregir lo que falló en los [ensayos](docs/08-ensayos.md): la mesa se bambolea, y la placa que frena el puente es débil.
- Revisión de una persona calificada.
- Planos acotados con las roscas de cada placa. Por ahora están solo en los modelos STEP.
- Confirmar las medidas con las piezas reales de cada proveedor.

Los avances del armado se anotan en [`ia/progreso.yaml`](ia/progreso.yaml).
