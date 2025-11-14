# Análisis del sector cárnico–vacuno en Argentina

Este repositorio contiene el código, los datos y los insumos cartográficos utilizados para el trabajo práctico de Economía Regional sobre el sector cárnico–vacuno en Argentina. El objetivo es reproducir los cálculos, gráficos y mapas incluidos en el informe final.

## Estructura del proyecto

- `raw/`  
  Datos originales sin procesar. Incluye:
  - Archivos CSV/Excel de fuentes oficiales.
  - Shapefiles y demás insumos geoespaciales.

- `data/`  
  Datos procesados y generados a partir de `raw/`:
  - Nuevos CSV con variables calculadas.
  - Tablas intermedias listas para análisis y visualización.

- `graphs/`  
  Salida gráfica del análisis:
  - Series de tiempo (stock bovino, % hembras faenadas, etc.).
  - Distribuciones espaciales y gráficos de torta.
  - Imágenes utilizadas en el informe (`.png`, etc.).

- `QGIS/`  
  Archivos del proyecto cartográfico:
  - Proyecto QGIS (`.qgz` / `.qgs`).
  - Estilos, layouts y cualquier recurso asociado al mapa.

- `scripts/`  
  Código fuente del ETL y análisis:
  - Scripts de Python para limpieza, transformación y generación de indicadores.
  - Código para crear los gráficos y exportar los datos finales.

- `venv/`  
  Entorno virtual de Python utilizado para el desarrollo del proyecto.

## Requisitos y entorno

Se recomienda trabajar dentro de un entorno virtual de Python:


```bash
python -m venv venv
venv\Scripts\activate #En Mac: source venv/bin/activate
pip install -r requirements.txt
```