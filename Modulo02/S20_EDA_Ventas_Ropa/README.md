# S20 · EDA de ventas de ropa en línea

**Módulo:** 02 · **Sesión:** 20 · Portafolio profesional y Exploratory Data Analysis (EDA) · **Fecha:** 2026-11-12

## Objetivo

Hacer un análisis exploratorio de un catálogo de 50,000 prendas de ropa para mujer vendidas en línea y resolver, con **pandas** y **Matplotlib**, los siete ejercicios que se pidieron en clase:

1. Encontrar los 10 productos con mayor precio final.
2. Calcular las unidades vendidas promedio por categoría.
3. Identificar las cinco subcategorías con mayor tasa promedio de devolución.
4. Crear una columna `stock_status` que clasifique los productos como "Sin stock", "Stock bajo" (1 a 10 unidades) o "Stock disponible" (más de 10).
5. Agrupar por `season` y calcular precio promedio, unidades vendidas y tasa de devolución.
6. Crear una gráfica que compare unidades vendidas por temporada.
7. Exportar el resultado del ejercicio 4 a un archivo CSV.

## Cómo lo hice

**1. Datos.** Descargué de Kaggle el archivo `women_clothing_50k.csv` y lo guardé en `data/raw/` sin modificarlo.

**2. Exploración.** Revisé la estructura con `info()`, busqué nulos y duplicados, vi los rangos con `describe()` y conté los productos por categoría y por temporada. Los datos venían completos y sin duplicados.

**3. Precio final.** El dataset no trae el precio final, solo el precio de lista (`price_usd`) y el porcentaje de descuento. Lo calculé como `price_usd × (1 − discount_percent / 100)`.

**4. Ejercicios.** Resolví los ejercicios 1, 2, 3 y 5 con `nlargest`, `groupby`, `mean`, `sum` y `agg`. Para el 4 escribí una función con `if` / `elif` y la apliqué con `apply`. La gráfica del ejercicio 6 es de barras con Matplotlib, y el ejercicio 7 lo exporté con `to_csv`.

## Resultados

| Ejercicio | Resultado |
|---|---|
| 1. Mayor precio final | Los 10 son abrigos (Coats), entre 255 y 273 dólares |
| 2. Unidades promedio por categoría | Tops vende más en promedio (197.5) y Sweaters menos (174.6) |
| 3. Mayor tasa de devolución | Mini Dress, Straight Jeans, Wrap Dress, Skinny Jeans y Maxi Dress, alrededor de 14 % |
| 4. `stock_status` | 36,164 con stock disponible, 10,121 con stock bajo y 3,715 sin stock |
| 5. Resumen por temporada | Winter es la más cara, Summer la más barata y la que más vende |
| 6. Gráfica | `outputs/unidades_por_temporada.png` |
| 7. CSV | `outputs/productos_stock_status.csv` |

![Unidades vendidas por temporada](outputs/unidades_por_temporada.png)

## Qué aprendí

- Que antes de resolver hay que revisar las columnas: el "precio final" que pedía el ejercicio no existía y tuve que calcularlo.
- A usar `groupby` con `mean`, `sum` y `agg` para resumir una tabla grande por categoría, subcategoría o temporada.
- A crear una columna nueva con una función propia y `apply`, y a comprobar después que la clasificación quedó bien.
- Que la media puede engañar cuando hay valores extremos: las unidades vendidas tienen media de 185 pero mediana de 59.
- A guardar una gráfica y un CSV en `outputs/` con rutas relativas.

## Archivos

| Archivo | Contenido |
|---|---|
| `notebooks/01_eda_ventas_ropa.ipynb` | Carga, exploración y los siete ejercicios |
| `notebooks/02_reporte_pdf.ipynb` | Generación del reporte PDF |
| `GUIA_PROCESO.md` | Procedimiento en VS Code y momento de cada captura |
| `outputs/unidades_por_temporada.png` | Gráfica del ejercicio 6 |
| `outputs/productos_stock_status.csv` | Resultado del ejercicio 4 exportado (ejercicio 7) |
| `outputs/S20_EDA_Ventas_Ropa.pdf` | Reporte final |
| `outputs/capturas/` | Capturas de pantalla del proceso |

## Cómo replicarlo

1. Descargar `women_clothing_50k.csv` de [Kaggle](https://www.kaggle.com/datasets/razanihababdellatif/womens-e-commerce-clothing-reviews-and-sales) (se necesita una cuenta) y guardarlo en `data/raw/`. El archivo no está en el repositorio.
2. Abrir `notebooks/01_eda_ventas_ropa.ipynb` en VS Code (o Jupyter Lab) con el entorno `.venv` del repositorio, reiniciar el kernel, ejecutar todas las celdas y guardar.
3. Ejecutar `notebooks/02_reporte_pdf.ipynb`. Necesita Google Chrome y las librerías `nbconvert` y `pypdf` de `requirements.txt`.

El detalle de cada paso y de las capturas está en [`GUIA_PROCESO.md`](GUIA_PROCESO.md).

## Referencias

- TCS Empowers / TecNM CPFIA. *Sesión 20: Portafolio profesional y Exploratory Data Analysis (EDA)*.
- Razan Ihab Abdellatif. [Women's E-Commerce Clothing Reviews and Sales](https://www.kaggle.com/datasets/razanihababdellatif/womens-e-commerce-clothing-reviews-and-sales). Kaggle.
- [Documentación de pandas](https://pandas.pydata.org/docs/).
- [Documentación de Matplotlib](https://matplotlib.org/stable/).
