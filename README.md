# Proyecto_final_Olist
Análisis exploratorio (EDA) con Python y un dashboard en Power BI sobre las ventas de Olist, una tienda online de Brasil.


## Objetivo

Ver cómo han ido las ventas, dónde y cuándo compran los clientes y, sobre todo, si los retrasos en la entrega influyen en la nota que ponen en las reseñas.

## Datos

Se usan dos datasets de Kaggle:

- **Olist Brazilian E-commerce**: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce. Son 8 tablas con pedidos, productos, clientes, vendedores, pagos y reseñas.
- **Brazilian Cities**: https://www.kaggle.com/datasets/crisparada/brazilian-cities. Tiene datos de los municipios de Brasil (población, IDHM, PIB...).

Las dos fuentes se unen por la ciudad y el estado del cliente. El archivo `olist_geolocation_dataset.csv` no se ha subido porque pesa más de 60 MB y no se usa.

El dataset final tiene **112.271 filas y 47 columnas** (cada fila es un producto de un pedido).

## Carpetas

- `data/raw`: datos originales.
- `data/processed`: aquí se guarda el dataset final al ejecutar el notebook 01. No se sube a GitHub porque pesa unos 50 MB.
- `notebooks`: `01_limpieza.ipynb` y `02_analisis.ipynb`.
- `dashboard`: archivo de Power BI.
- `img`: gráficos y capturas del dashboard.

## Cómo ejecutarlo

1. Instalar las librerías con `pip install -r requirements.txt`.
2. Ejecutar `01_limpieza.ipynb`. Crea `data/processed/olist_final.csv`.
3. Ejecutar `02_analisis.ipynb`.
4. Abrir `dashboard/Dashboard_Olist.pbix` con Power BI Desktop.

## Pasos seguidos

**1. Limpieza (notebook 01)**

- Se revisa cada tabla (nulos, duplicados, tipos).
- Se pasan las fechas a formato fecha y se eliminan 8 pedidos entregados sin fecha de entrega.
- Se dejan solo los pedidos de enero 2017 a agosto 2018, porque los otros meses tienen muy pocos datos.
- Se corrigen nombres de columnas, se traducen las categorías y los nulos se rellenan con la mediana o con `sin_categoria`.
- Se quitan las tildes de los nombres de las ciudades para poder unirlas con el dataset de ciudades.
- Los pagos se agrupan por pedido y de las reseñas se deja la más reciente.
- Se unen las tablas con `merge` y se crean columnas nuevas: año, mes, día de la semana, hora, días de entrega, entrega tarde, región, reseña negativa, etc.

**2. Análisis (notebook 02)**

- Análisis descriptivo: ventas por mes, categorías, regiones, días, horas, pagos, entregas y notas.
- Análisis estadístico: outliers del precio, intervalo de confianza, correlaciones, prueba t, chi-cuadrado y ANOVA.
- Los gráficos se guardan en `img/`.

**3. Dashboard (Power BI)**

Tiene 3 páginas con filtros de fecha, región, categoría y tipo de pago.

![Dashboard página 1](img/dashboard_1.png)

![Dashboard página 2](img/dashboard_2.png)

![Dashboard página 3](img/dashboard_3.png)

## Informe

**Cifras generales (enero 2017 - agosto 2018)**

| Indicador | Valor |
|---|---|
| Pedidos | 98.345 |
| Clientes | 95.113 |
| Ventas | 13,5 millones R$ |
| Ticket medio | 160,5 R$ |
| Días medios de entrega | 12,1 |
| Entregas tarde | 6,8 % |
| Nota media | 4,11 |

**Ventas**

Las ventas de 2018 (enero-agosto) son un 137 % más altas que las del mismo periodo de 2017. El mes con más ventas es noviembre de 2017 por el Black Friday. Las categorías que más venden son `health_beauty`, `watches_gifts` y `bed_bath_table`.

![Ventas por mes](img/01_ventas_mes.png)

**Dónde y cuándo se compra**

La región Sudeste tiene el 69 % de los pedidos. Se compra más de lunes a miércoles y entre las 10 y las 22 h. La mayoría de los pedidos se pagan con tarjeta de crédito.

**Entregas**

Norte y Nordeste son las regiones donde los pedidos tardan más (22 y 19,5 días de media) y el Nordeste es la que tiene más entregas tarde (12,8 %). Cuando el vendedor es del mismo estado que el cliente el pedido tarda la mitad (7,5 días frente a 14,7).

![Entregas tarde por región](img/06_tarde_region.png)

**Retrasos y nota**

Es el resultado más importante. Los pedidos que llegan a tiempo tienen una nota media de 4,29 y los que llegan tarde de 2,27. Además, el 62 % de los pedidos que llegan tarde tienen una reseña de 1 o 2 estrellas, frente al 9 % de los que llegan a tiempo. La prueba t y el chi-cuadrado salen significativos (p < 0,05).

![Nota según la entrega](img/10_nota_entrega.png)

**IDHM**

Hay una correlación positiva (r = 0,60) entre el IDHM de la ciudad y los pedidos por cada 10.000 habitantes. En cambio, el ticket medio es más alto en las ciudades con IDHM bajo.

![IDHM y pedidos](img/11_idhm_pedidos.png)

**Conclusiones**

1. Lo que más afecta a la nota del cliente es que el pedido llegue a tiempo.
2. Norte y Nordeste tienen las entregas más lentas. Tener más vendedores en esas zonas ayudaría.
3. En meses como el Black Friday habría que reforzar los envíos para no retrasarse.
4. Las ciudades con IDHM bajo compran menos pero gastan más por pedido.

**Limitaciones**

- Los datos son solo de 2017 y 2018 y de una única tienda.
- Algunos clientes (0,6 %) no se han podido unir con su ciudad.
- No se ha analizado el texto de las reseñas porque está en portugués.

## Herramientas

Python (Pandas, NumPy, Matplotlib, SciPy), Visual Studio Code, Jupyter y Power BI.
