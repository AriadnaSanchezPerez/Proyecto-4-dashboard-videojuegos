# Ventas mundiales de videojuegos (1980-2016)

Análisis exploratorio y dashboard en Google Sheets.

**Google Sheets (solo lectura): https://docs.google.com/spreadsheets/d/1HuH4VnVHkJAb7tl60vwKh0sOgYq-ASnUYlKJUnFkAR8/edit?usp=sharing

Para usar los filtros: Archivo → Hacer una copia.

## Datos

- **Fuente:** «Video Game Sales» (Gregory Smith), creado a partir de [vgchartz.com](https://www.vgchartz.com/). Publicado en Kaggle y descargado de su copia en [Zenodo](https://zenodo.org/record/5898311) (licencia CC BY 4.0).
- **Contenido:** videojuegos con más de 100.000 unidades vendidas. Las ventas están en millones de unidades, no en euros.
- **Tamaño original:** 16.598 filas y 11 columnas. Están en la carpeta `datos`.
- **Datos analizados:** 16.596 juegos y 15 columnas.

## Limpieza

1. Quitar un juego repetido (*Wii de Asobu: Metroid Prime*).
2. Unir las dos filas de *Madden NFL 13* (PS3, 2012), sumando sus ventas.
3. Dejar como «Sin año» los 270 juegos sin año. No se inventa el dato.
4. Tratar como «Sin año» un juego de Nintendo DS con año 2020, que es imposible porque los datos se recogieron en 2016.
5. Unificar como «Desconocida» las 261 editoras vacías o «Unknown».
6. Cambiar los códigos de plataforma por su nombre (X360 → Xbox 360) y crear la columna Fabricante.
7. Traducir los géneros al español.
8. Crear Década, Región principal y Superventas (1 millón de unidades o más).
9. Comprobar que las ventas globales son la suma de las regiones: solo hay diferencias de redondeo de 0,01 o 0,02.

## Análisis

- Se vendieron 8.920 millones de unidades. La media es de 0,54 millones por juego, pero la mediana solo de 0,17: unos pocos éxitos enormes suben la media.
- Los 2.081 superventas (el 13 % de los juegos) suman el 64 % de las ventas.
- **Regiones:** Norteamérica 49 %, Europa 27 %, Japón 15 % y resto del mundo 9 %.
- **Fabricantes:** Sony (40 %) y Nintendo (39 %) casi empatan; Microsoft tiene el 15 %.
- **Géneros:** Acción (1.751 M) y Deportes (1.331 M) venden más en total. Por juego, Plataformas es el que más vende (0,94 M de media).
- **Japón es distinto:** allí se vende el 38 % de los juegos de rol, pero solo el 4 % de los de disparos.
- **Evolución:** las ventas crecen hasta 2008, el año récord, y después bajan.

## Dashboard

El diseño tiene una barra lateral con los filtros (género y década) y 4 indicadores: juegos, ventas totales, media por juego y superventas. A la derecha hay 3 gráficos:

- **Columnas apiladas:** ventas por año y región.
- **Tarta:** ventas por fabricante.
- **Barras horizontales:** ventas por género.

También hay 2 tablas: ventas por región y top 5 editoras. El gráfico por años no usa el filtro de década y el de géneros no usa el filtro de género, para poder comparar.

## Conclusiones

1. Pocos juegos concentran la mayoría de las ventas.
2. Norteamérica es el mercado principal, pero Japón tiene gustos propios: prefiere el rol y apenas compra juegos de disparos.
3. El mercado de juegos físicos tuvo su máximo en 2008.

**Limitaciones:** solo incluye juegos con más de 100.000 unidades y ventas físicas, no descargas digitales. Los años 2016 y 2017 están incompletos porque los datos se recogieron en 2016, y no aparecen en el gráfico por años los juegos de 2017.
