# Del mueble al corte

1. **Diseño con medidas variables.** Ancho, alto y profundidad cambian según el pedido. El resto se recalcula.
2. **Despiece.** Lista de piezas con medida final, espesor, veta y qué cantos llevan tapacanto.
3. **Descuento del tapacanto.** Restar su espesor de la medida de corte. Es el error más común.
4. **Acomodo en placa.** Con fresa de 6 mm, dejar 6 mm entre piezas (un solo corte para las dos) o 12 mm. Con 8 mm queda una tira de 2 mm suelta que puede saltar. Dejar libres los 40 mm del borde, donde van las prensas.
5. **Mecanizado.** Orden: agujeros, ranuras, corte exterior. Cada pieza va con 4 puentes o más, de 10 mm de largo por 5 de alto, para que no se suelte.
6. **Simulación.** Revisar en pantalla el recorrido completo, sobre todo cerca de las prensas.
7. **Aprobación de una persona.** Alguien mira la simulación y la firma antes de cortar.
8. **Corte, etiqueta y control.** Etiquetar cada pieza al bajarla y medir una de cada tanda.

## Qué automatizar primero

| Etapa | Con IA o programa | Con una persona |
| --- | --- | --- |
| Pedido y presupuesto | Arma el borrador | Confirma medidas y precio |
| Diseño y despiece | Genera a partir de las medidas | Revisa |
| Acomodo y archivo de corte | Genera y simula | Aprueba antes de cortar |
| Carga, corte y descarga | — | Opera y supervisa |
| Tapacanto, armado y colocación | Da las instrucciones | Hace |

El archivo de corte **nunca va directo a la máquina** sin que una persona lo apruebe.
