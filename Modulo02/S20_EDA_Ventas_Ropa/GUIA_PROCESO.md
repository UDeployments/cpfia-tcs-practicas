# Procedimiento en VS Code

Este documento describe cómo se ejecutó la práctica y en qué momento se tomó cada captura del reporte, para que cualquier persona pueda replicarla. Los notebooks se trabajaron en Visual Studio Code con la extensión de Jupyter; en Jupyter Lab los pasos son equivalentes.

**Requisito:** el entorno `.venv` del repositorio con las librerías de `requirements.txt`.

**Capturas para el reporte:** en los puntos marcados con 📷 se toma una captura de pantalla y se guarda en `outputs/capturas/` con el nombre indicado, en `.png` o `.jpg`. El notebook `02_reporte_pdf.ipynb` busca las capturas por ese nombre exacto. En Mac: `Cmd + Shift + 4`, luego `Espacio` y clic sobre la ventana.

---

## 1. Descargar el dataset

1. Iniciar sesión en Kaggle y abrir el dataset [Women's E-Commerce Clothing Reviews and Sales](https://www.kaggle.com/datasets/razanihababdellatif/womens-e-commerce-clothing-reviews-and-sales/data?select=women_clothing_50k.csv).
2. En la sección **Data**, seleccionar `women_clothing_50k.csv` y descargarlo.
3. Guardar el archivo en `data/raw/women_clothing_50k.csv`.

> 📷 **Captura `01_kaggle_dataset.png`:** la página del dataset en Kaggle con `women_clothing_50k.csv` seleccionado y la vista previa de sus columnas.

## 2. Abrir el notebook

1. En VS Code, abrir la carpeta `Practicas` del repositorio con **File → Open Folder**.
2. Abrir `Modulo02/S20_EDA_Ventas_Ropa/notebooks/01_eda_ventas_ropa.ipynb`.
3. Verificar en la esquina superior derecha que el kernel sea el entorno `.venv` (Python 3.13). Si no, dar clic en **Select Kernel** y elegirlo.

> 📷 **Captura `02_entorno.png`:** el notebook abierto, con el explorador de archivos mostrando el CSV en `data/raw/` y el kernel `.venv` visible a la derecha.

## 3. Ejecutar el notebook completo

Dar clic en **Restart** y después en **Run All** en la barra del notebook. Todas las celdas se ejecutan en orden en pocos segundos.

## 4. Carga y exploración

Revisar la salida de las secciones 3 y 4: el tamaño del dataset (50,000 filas y 15 columnas), las primeras filas y el resultado de `info()`.

> 📷 **Captura `03_carga_eda.png`:** la celda de `df.info()` con su salida completa, donde se ven las 15 columnas sin nulos.

## 5. Precio final

En la sección 5 se calcula la columna `final_price` a partir del precio de lista y el descuento.

> 📷 **Captura `04_precio_final.png`:** la celda del cálculo de `final_price` y la tabla con las primeras filas, donde se ven el precio, el descuento y el precio final.

## 6. Ejercicios

Para cada ejercicio de la sección 6 se toma una captura que muestre su celda de código y el resultado completo. Si el resultado no cabe en una sola pantalla, se reduce el zoom de VS Code con `Cmd + -`.

> 📷 **Captura `05_ejercicio1_top10_precio.png`:** ejercicio 1, el código con `nlargest` y la tabla de los 10 productos con mayor precio final.

> 📷 **Captura `06_ejercicio2_unidades_categoria.png`:** ejercicio 2, el código con `groupby` y las unidades vendidas promedio de las 15 categorías.

> 📷 **Captura `07_ejercicio3_devoluciones.png`:** ejercicio 3, el código y las cinco subcategorías con mayor tasa de devolución.

> 📷 **Captura `08_ejercicio4_stock_status.png`:** ejercicio 4, la función `clasificar_stock`, las primeras filas con la columna `stock_status` y la tabla de revisión con los tres grupos.

> 📷 **Captura `09_ejercicio5_resumen_temporada.png`:** ejercicio 5, el código con `agg` y la tabla del resumen por temporada.

> 📷 **Captura `10_ejercicio6_grafica.png`:** ejercicio 6, el código y la gráfica de barras completa.

## 7. Ejercicio 7: CSV exportado

1. Guardar el notebook con `Cmd + S` para que el reporte incluya todos los resultados.
2. En el explorador de VS Code, abrir `outputs/productos_stock_status.csv`.

> 📷 **Captura `11_ejercicio7_csv.png`:** el archivo CSV abierto en VS Code, con su ruta en `outputs/` visible en el explorador.

## 8. Reporte PDF

1. Abrir `notebooks/02_reporte_pdf.ipynb` con el mismo kernel `.venv`.
2. Dar clic en **Restart** y **Run All**. La lista de la sección 3 indica si falta alguna captura.
3. El reporte queda en `outputs/S20_EDA_Ventas_Ropa.pdf`. Este notebook usa `nbconvert`, `pypdf` y Google Chrome para convertir el notebook 01 a PDF.

| Orden en el PDF | Contenido |
|---|---|
| 1 | Portada con los siete ejercicios y cómo se resolvió cada uno |
| 2 a 12 | Las 11 capturas, de `01_kaggle_dataset` a `11_ejercicio7_csv` |
| 13 en adelante | Notebook `01_eda_ventas_ropa.ipynb` completo |
