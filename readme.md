
# Predicción de costos de equipos en Google Colab

## AGENTE IA
Ingresar al siguiente enlace en el que se redirige a un agente conversacional con el que puede interacuar y responder las dudas que tenga respecto al proyecto. 

**Enlace:** https://chatgpt.com/g/g-6a67809268f88191a108875172cb0948-forecastiq

## Descripción del proyecto

Este proyecto desarrolla una metodología de Ciencia de Datos para analizar la relación entre los precios históricos de tres materias primas, denominadas **X, Y y Z**, y el costo de adquisición de dos equipos críticos para un proyecto de construcción.

El análisis incluye:

- Exploración y validación de los datos.
- Análisis de correlación entre las materias primas y los equipos.
- Entrenamiento de modelos de Regresión Lineal y Random Forest.
- Comparación de modelos mediante MAE, RMSE y R².
- Validación de Prophet frente a un modelo Naïve.
- Proyección de las materias primas.
- Estimación futura del costo de los equipos.

El notebook fue preparado para ejecutarse principalmente en **Google Colab**.

---

## Archivos del repositorio

La estructura recomendada del repositorio es la siguiente:

```text

│
├── costos_operativos.ipynb
├── informe del caso.pdf
├── data/
│   ├── X.csv
│   ├── Y.csv
│   ├── Z.csv
│   └── historico_equipos.csv
│
├── Arquitectura propuesta en la nube/
│   ├── arquitectura.png
├── README.md
```

El archivo principal del proyecto es:

```text
costos_operativos.ipynb
```

---

# Ejecución en Google Colab

## Opción 1. Abrir el notebook desde GitHub

1. Ingresar al repositorio en GitHub.
2. Abrir el archivo:

```text
costos_operativos.ipynb
```

3. Seleccionar la opción:

```text
Open in Colab
```

También se puede ingresar directamente a Google Colab y seleccionar:

```text
Archivo > Abrir cuaderno > GitHub
```

Luego se debe pegar la URL del repositorio o buscarlo por nombre.

---

## Cargar los archivos manualmente en Google Colab

Una vez abierto el notebook, los cuatro archivos CSV deben cargarse en la ubicación /content.

Se deben cargar los siguientes cuatro archivos:

```text
X.csv
Y.csv
Z.csv
historico_equipos.csv
```

Los nombres deben mantenerse exactamente como aparecen anteriormente, ya que el notebook utiliza esos nombres para localizar los archivos.

---

## Carga de los datos en el notebook

El notebook utiliza la carpeta temporal de Google Colab:

```text
/content
```

## Orden de ejecución

Para reproducir el análisis correctamente:

1. Abrir el notebook en Google Colab.
2. Ejecutar la celda de instalación de dependencias.
3. Cargar los cuatro archivos CSV.
4. Verificar que estén disponibles en `/content`.
5. Ejecutar las celdas del notebook en orden.
6. Revisar las métricas y las proyecciones generadas.

---

## Resultados principales

La Regresión Lineal presentó el mejor desempeño para estimar el costo de los dos equipos.

Aunque Random Forest es un modelo más flexible, obtuvo más errores en los datos de prueba. Por desempeño, interpretabilidad y parsimonia, se seleccionó la Regresión Lineal como modelo definitivo.

Para el pronóstico de las materias primas se compararon Prophet y un modelo Naïve. La validación retrospectiva mostró que el modelo Naïve obtuvo menores errores para X, Y y Z, por lo que fue utilizado para generar las proyecciones finales.

---

## Limitaciones

- Las estimaciones dependen de la calidad de los datos históricos.
- El modelo utiliza únicamente los precios de las materias primas X, Y y Z.
- No se incorporan variables como inflación, tipo de cambio, costos logísticos o condiciones comerciales.
- Las proyecciones apoyan la planeación financiera, pero no garantizan el comportamiento futuro del mercado.
- El horizonte de predicción es de corto plazo.

---

## Autor

**José Carlos Martínez Blanco**