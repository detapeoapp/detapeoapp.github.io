# Algoritmos de optimización - Problema 3

**Autor:** Javier Camara Ezquerra

## Problema resuelto

Se combinan cinco cifras distintas del 1 al 9 con los cuatro operadores `+`, `-`, `*` y `/`, utilizando cada operador una sola vez y respetando la prioridad habitual de las operaciones.

La expresión contiene cinco cifras porque cuatro operadores alternados necesitan una cifra inicial y otra después de cada operador:

`cifra - operador - cifra - operador - cifra - operador - cifra - operador - cifra`

## Notebook final

- `Javier_Camara_Ezquerra_Algoritmos_Problema_3.ipynb`: versión final, explicada y preparada para su ejecución.

El PDF, el notebook ejecutado, el HTML y el Word se adjuntan por separado en la entrega del aula virtual. El repositorio actúa como copia de respaldo del código.

## Equipo de referencia

- Intel Core i5 750 a 2,67 GHz.
- 8 GB de RAM a 1333 MHz.
- AMD Radeon HD 5800 Series, 1 GB.
- 932 GB de almacenamiento.

El algoritmo se ejecuta principalmente en la CPU. La tarjeta gráfica no interviene. Los tiempos se recalculan cada vez que se ejecuta el notebook y pueden variar según la carga del equipo; por ello, la comparación se apoya también en el número de expresiones, estados y transiciones.

## Resultados principales

- 15.116.544 posibilidades si se permiten repeticiones.
- 362.880 expresiones al impedir repeticiones.
- 3.408 resultados racionales distintos.
- Mínimo global: `-495/7`.
- Máximo global: `473/6`.
- Enteros alcanzables: todos desde `-69` hasta `77`.
- Enteros no alcanzables dentro del intervalo global: `-70` y `78`.
- La programación dinámica reduce el recuento de pasos/transiciones de 1.451.520 a 191.712 para esta instancia, un 86,79 %.
