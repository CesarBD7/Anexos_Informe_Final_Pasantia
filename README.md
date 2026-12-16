# Anexos_Informe_Final_Pasantia
## Instrucciones de instalación y ejecución

Sigue estos pasos **en orden** antes de abrir los cuadernos:

### 1. Descargar el repositorio
Clona este repositorio o descárgalo como `.zip` desde GitHub (`Code` → `Download ZIP`) y descomprímelo en una carpeta de trabajo en tu equipo.

### 2. Descargar y ejecutar el instalador del entorno (Anexo 9.1)
1. Descarga el archivo `.zip` del **instalador del entorno** incluido en el repositorio.
2. Descomprime el archivo en tu carpeta local.
3. Ejecuta el instalador siguiendo las instrucciones incluidas en su interior para crear el entorno de Python con TensorFlow, Keras, NumPy, Pandas, Matplotlib, Scikit-Learn y demás dependencias necesarias.

> **Nota:** Este entorno es independiente del entorno de Python de ArcGIS Pro para evitar conflictos de dependencias entre TensorFlow y `ArcPy`.

### 3. Descargar y descomprimir la serie histórica (`linea_de_tiempo_v2.nc`)
1. Descarga el archivo `.zip` que contiene `linea_de_tiempo_v2.nc`.
2. Descomprímelo para obtener el archivo `linea_de_tiempo_v2.nc`.
3. Coloca `linea_de_tiempo_v2.nc` dentro de la carpeta de datos configurada en el proyecto (por ejemplo, `./datos/`), o verifica que la ruta en la **celda 2** del Anexo 9.1 apunte exactamente a la ubicación donde lo guardaste.

### 4. Ejecutar el Anexo 9.1 en Jupyter Notebook
1. Abre **Jupyter Notebook** asegurándote de tener activado el **entorno recién instalado** en el paso 2.
2. Abre el cuaderno correspondiente al **Anexo 9.1**.
3. Verifica las rutas relativas de entrada (`linea_de_tiempo_v2.nc` y `Recorte1.shp`, según corresponda) y de salida (`./salidas/`).
4. Ejecuta todas las celdas en secuencia. Al finalizar, se generará el archivo comprimido:
   ```text
   ./salidas/pronosticos_convlstm_interanual_2026_2027.npz
5. Ejecutar el Anexo 9.2 en ArcGIS Notebooks
Abre ArcGIS Pro y carga el cuaderno del Anexo 9.2 en ArcGIS Notebooks.
Verifica en la celda 2 que RUTA_NPZ apunte al archivo ./salidas/pronosticos_convlstm_interanual_2026_2027.npz generado en el paso anterior, junto con la ruta del límite del área de estudio (Recorte1.shp) y la carpeta de históricos (Historico_Recortado).
Ejecuta todas las celdas en orden para generar:
Capas GeoTIFF del pronóstico (originales y recortadas en EPSG:9377).
Mosaic Dataset y archivo multidimensional Pronostico_ConvLSTM_2026_2027.crf.
Tablas de superficie en hectáreas: area_historica_2015_2026.csv y area_predicha_2026_2027.csv.
Gráfica comparativa de la serie histórica y el pronóstico 2026–2027.
