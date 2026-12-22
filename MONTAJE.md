# KobraLink Hardware R4 · Montaje en la Kobra Go

[Inicio](README.md) · [KobraLink Software](https://github.com/JD154/kobralink-software) · [Lista de materiales](README.md#parts) · [Diagrama de soldadura](wiring/usb-c.svg) · [Tabla de conexiones](wiring/pinout.md)

![Adaptador R4 con alimentación por USB-C](images/adapter-r4-usb.png)

En la AKGO probada, el [bracket de Open Bench Rail](NOTICE.md#rail-bracket) entró en el riel derecho sin modificaciones. El ribbon original quedó algo tenso. Comprueba su alcance antes de fijar el módulo y deja holgura en ambos conectores. El posible desplazamiento del soporte queda para otra revisión.

## Impresión en PETG

Imprime el [plate R4](print/plate-r4.3mf) con las pestañas hacia arriba y la [guía normal](print/idc-guide-normal.3mf) con la abertura grande hacia arriba. Usa escala del 100 %. Como punto de partida, prueba capas de 0,20 mm, cuatro perímetros en el plate y tres en la guía. El bracket y sus dos clips se obtienen por separado.

## Placa perforada y soldadura

1. Corta la perforada a 17 columnas × 10 filas de paso 2,54 mm. La medida nominal es 43,18 × 25,40 × 1,60 mm. Ajusta los bordes y prueba el calce sin componentes.
2. Con el USB-C hacia la izquierda, coloca dos zócalos de 1 × 8 en F1 y F10, de C1 a C8. Las dos tiras macho de 1 × 5 van en C16 y C17, de F3 a F7.
3. Retira el ESP y desconecta la alimentación y el ribbon. Voltea la placa de izquierda a derecha. En la [vista de soldadura](wiring/usb-c.svg) el USB-C queda a la derecha. Suelda fuera del plate los diez puentes aislados, deja libres los apoyos y comprueba cada conexión y la ausencia de cortos entre 5 V y GND.
4. Cuando enfríen las soldaduras, instala la guía sobre las bases negras. Por la cara de componentes, con el USB-C a la izquierda, la ranura queda a la derecha. La pestaña de la ficha debe impedir la inserción al revés.

## Montaje en el riel derecho

1. Une el plate al bracket con los dos clips. Con el ESP retirado, desliza el extremo de la perforada del lado del USB-C bajo los ganchos fijos. Baja el lado del ribbon hasta que encajen ambas pestañas.
2. Comprueba que ningún cable esté atrapado y coloca el ESP en los zócalos. Con la impresora apagada, desconecta el ribbon de la controladora y conéctalo al adaptador respetando la guía.
3. Alimenta el conjunto por el USB-C de la S2. El [JST opcional](optional/README.md) queda fuera de este montaje. Nunca combines ambas entradas.

[Tabla de conexiones](wiring/pinout.md) · [Referencias](NOTICE.md)

## Instalación del software

Con el adaptador montado, sigue la [guía en español de KobraLink Software](https://github.com/JD154/kobralink-software/blob/main/docs/es.md) para instalar el servicio en Linux, grabar el firmware en la S2 y comprobar la conexión.
