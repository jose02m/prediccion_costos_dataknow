# JUSTIFICACIÓN DE LA ARQUITECTURA PROPUESTA

La arquitectura propuesta utiliza servicios de Google Cloud. Inicialmente, los archivos históricos de las materias primas X, Y y Z, junto con el histórico de los equipos, se almacenan en Google Cloud Storage.

Posteriormente, los datos son consumidos desde Vertex AI Workbench, que funciona como un entorno de notebooks similar a Google Colab. En este servicio se realiza la limpieza de los datos, el análisis exploratorio, el entrenamiento de los modelos, su evaluación y la generación de las proyecciones.

Los modelos, métricas y resultados generados se almacenan nuevamente en Cloud Storage. Finalmente, una aplicación desplegada en Cloud Run consume estos resultados y los presenta al evaluador mediante una interfaz web o un agente conversacional.

El agente también puede consultar fuentes externas para complementar la predicción con tendencias del mercado, noticias del sector o información económica.