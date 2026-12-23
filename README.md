# ¿Suena igual el mundo?

## Análisis de las tendencias musicales internacionales a partir de las listas de Spotify

Proyecto de visualización de datos desarrollado para la asignatura **M2.859 Visualización de datos**, del Máster Universitario en Ciencia de Datos de la Universitat Oberta de Catalunya (UOC).

### Objetivo

Explorar las similitudes y diferencias entre las listas musicales de Spotify de distintos países, analizar la permanencia y estabilidad de las canciones en los rankings y estudiar las características musicales de las canciones más populares en cada mercado.

### Preguntas de investigación

- ¿Qué países presentan rankings musicales más similares?
- ¿Qué canciones permanecen más tiempo en las listas?
- ¿Existe relación entre la permanencia y la estabilidad de las canciones?
- ¿Qué diferencias existen entre los perfiles musicales de distintos países?
- ¿Cómo evolucionan estos perfiles a lo largo del tiempo?

### Datos

El proyecto utiliza el conjunto de datos *Top Spotify Songs in 73 Countries (Daily Updated)*, publicado por Asaniczka en Kaggle.

Fuente: https://www.kaggle.com/datasets/asaniczka/top-spotify-songs-daily-updated

### Tecnologías

- Python
- Pandas y NumPy
- Plotly
- Streamlit

### Estructura del proyecto

- `app/`: aplicación interactiva.
- `src/`: funciones de análisis e indicadores.
- `data/processed/`: datos procesados utilizados por la aplicación.
- `notebooks/`: exploración y análisis inicial.
- `assets/`: recursos gráficos.

### Ejecución local

1. Clonar o descargar el repositorio.
2. Instalar las dependencias:

   `pip install -r requirements.txt`

3. Ejecutar la aplicación:

   `streamlit run app/app.py`

### Licencia

Consultar el archivo LICENSE de este repositorio.
