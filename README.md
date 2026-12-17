# Calculadora de precio y margen

¿A cuánto lo vendo? Pones lo que te cuesta cada unidad y el margen que quieres ganar, y te dice a cuánto ponerlo en la tienda, con el IVA de Chile (19 %) y la comisión del medio de pago ya descontados. También te dice cuánto te queda por venta y bajo qué precio pierdes plata.

**Úsala en línea:** [estudiosvart.com/recursos/calculadora-precio](https://estudiosvart.com/recursos/calculadora-precio/)

## Cómo funciona

- Costo = materiales + mano de obra + empaque + envío que pagas tú.
- La comisión se cobra sobre el total y el margen es sobre el precio sin IVA.
- El precio se redondea hacia arriba: bajo $10.000 termina en 90 (4.490); desde ahí, en 990 (15.990).
- Las fórmulas son las mismas de la planilla en Excel, probadas en Google Sheets.

## Usarla en tu web

Es un solo archivo, `index.html`, sin dependencias. Súbelo a tu hosting o ábrelo en el navegador. Para cambiar el IVA o los colores, edita las variables de `:root` y la función `calcular`.

## Con tu IA

Pégale a Claude, ChatGPT o Cursor: "Toma el index.html de github.com/estudiosvart/calculadora-precio y adáptalo a mi tienda: [tu país, tu IVA, tus colores]".

La versión en Excel para todo tu catálogo está gratis en [estudiosvart.com/recursos/calculadora-precio](https://estudiosvart.com/recursos/calculadora-precio/).

Más recursos de Estudio Svart en [estudiosvart/recursos](https://github.com/estudiosvart/recursos). Licencia MIT.
