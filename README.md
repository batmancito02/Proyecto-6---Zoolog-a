<img width="451" height="678" alt="image" src="https://github.com/user-attachments/assets/97fcaf6e-0cdf-4ca8-ada3-d135af9e8e2a" />



# Proyecto 06 · Hábitos de sueño de mamíferos

Análisis exploratorio de datos (EDA) del conjunto **`msleep`**, incluido en el paquete `ggplot2`, para estudiar los hábitos de sueño y algunas características físicas de distintas especies de mamíferos.

## Descripción del proyecto

Este proyecto analiza información de 83 registros de mamíferos con el objetivo de describir cuánto duermen, cuánto tiempo permanecen despiertos y cómo varían algunas características físicas, como la masa corporal y la masa cerebral.

El análisis está orientado a un equipo de divulgación zoológica que necesita elaborar fichas informativas claras, comparables y respaldadas por datos.

> **Pregunta principal:** ¿Qué representa un sueño habitual en este conjunto de datos y qué medidas tienen suficiente cobertura para publicarse?

## Objetivos

- Conocer la estructura y el contenido del conjunto de datos.
- Evaluar la calidad de los datos e identificar valores ausentes.
- Clasificar las variables según las escalas de medición NOIR.
- Analizar la distribución de las variables cualitativas y cuantitativas.
- Calcular medidas de tendencia central y dispersión.
- Identificar posibles valores extremos sin eliminarlos automáticamente.
- Representar los resultados mediante gráficos univariantes.
- Formular conclusiones descriptivas teniendo en cuenta las limitaciones de los datos.

## Datos utilizados

Se utiliza el conjunto `msleep` de **`ggplot2`**.

| Característica | Descripción |
|---|---|
| Registros | 83 |
| Variables | 11 |
| Unidad de observación | Un registro por especie o taxón |
| Fuente | Conjunto `msleep` de `ggplot2` |
| Archivo de datos | `datos/datos.csv` |

Cada fila representa un registro de una especie o taxón; **no representa a un animal individual**. Por ello, los resultados describen los registros incluidos en el conjunto y no deben interpretarse como mediciones de todos los individuos de cada especie ni como una representación exhaustiva de todos los mamíferos.

### Variables principales

| Variable | Descripción |
|---|---|
| `name` | Nombre común |
| `genus` | Género |
| `vore` | Tipo de alimentación |
| `order` | Orden taxonómico |
| `conservation` | Estado o categoría de conservación |
| `sleep_total` | Horas totales de sueño al día |
| `sleep_rem` | Horas de sueño REM |
| `sleep_cycle` | Duración del ciclo de sueño |
| `awake` | Horas despierto al día |
| `brainwt` | Masa cerebral |
| `bodywt` | Masa corporal |

## Herramientas y tecnologías

- **Python**: lenguaje utilizado para el análisis.
- **Pandas**: carga, exploración y manipulación de datos.
- **NumPy**: operaciones numéricas.
- **Matplotlib**: creación de gráficos.
- **Seaborn**: visualización estadística.
- **Jupyter Notebook**: desarrollo y documentación del análisis.

## Proceso de análisis

El notebook está organizado en ocho etapas:

1. **Problema y unidad de observación:** definición del objetivo, destinatario y alcance del análisis.
2. **Inspección y calidad:** revisión de dimensiones, valores ausentes y plausibilidad de las variables.
3. **Escalas NOIR:** clasificación de las variables según su escala de medición.
4. **Análisis de categorías:** estudio de las variables de alimentación y orden taxonómico.
5. **Tendencia central:** cálculo e interpretación de media, mediana y moda.
6. **Dispersión y valores extremos:** análisis del rango, cuartiles, desviación típica y posibles valores atípicos.
7. **Visualización:** creación de gráficos para facilitar la interpretación de los datos.
8. **Conclusión de negocio:** elaboración de una ficha científica con hallazgos y limitaciones.

## Principales resultados

### Hábitos de sueño

- La media de sueño total es de **10,43 horas al día**.
- La mediana es de **10,10 horas al día**.
- La moda es de **12,50 horas al día**.
- La distribución del sueño total presenta una media y una mediana próximas, por lo que ambas ofrecen una referencia razonable del centro de los datos.

### Masa corporal

- La media de masa corporal es de **166,14 kg**.
- La mediana es de **1,67 kg**.
- La diferencia entre ambas medidas refleja una distribución fuertemente asimétrica: unos pocos registros de mamíferos de gran tamaño elevan considerablemente la media.
- Por este motivo, la mediana resulta más representativa para describir el valor central de esta variable.

### Tipo de alimentación

Entre los **76 registros con información disponible**:

| Tipo de alimentación | Número de registros | Porcentaje |
|---|---:|---:|
| Herbívoros | 32 | 42,1 % |
| Omnívoros | 20 | 26,3 % |
| Carnívoros | 19 | 25,0 % |
| Insectívoros | 5 | 6,6 % |

Los herbívoros son el grupo más frecuente dentro de los registros con información disponible.

## Calidad y limitaciones de los datos

No todas las variables tienen el mismo nivel de cobertura. Los porcentajes de valores ausentes más relevantes son:

| Variable | Valores ausentes | Porcentaje |
|---|---:|---:|
| `sleep_cycle` | 51 | 61,45 % |
| `conservation` | 29 | 34,94 % |
| `brainwt` | 27 | 32,53 % |
| `sleep_rem` | 22 | 26,51 % |
| `vore` | 7 | 8,43 % |

Las variables `name`, `genus`, `order`, `sleep_total`, `awake` y `bodywt` no presentan valores ausentes.

**Criterios de interpretación:**

- Un valor ausente no equivale a cero.
- Las variables con muchos datos ausentes deben utilizarse con cautela y mostrando siempre el número de observaciones disponibles.
- Los valores extremos no se eliminan automáticamente: pueden corresponder a diferencias biológicas reales entre especies.
- La variable `conservation` requiere precaución al interpretarse, ya que sus categorías no forman una escala ordinal homogénea.
- El análisis es descriptivo y no permite establecer relaciones causales.

## Visualizaciones

El notebook incluye los siguientes gráficos:

1. Histograma de las horas de sueño total, con media y mediana.
2. Histograma de la masa corporal en escala lineal.
3. Histograma de la masa corporal en escala logarítmica.
4. Gráfico de barras del tipo de alimentación.
5. Diagrama de cajas de las horas que los mamíferos permanecen despiertos.
6. Histograma de la masa cerebral en escala logarítmica.

Las escalas logarítmicas permiten visualizar variables con valores muy alejados entre sí, como las masas corporales y cerebrales.

## Estructura del repositorio

```text
proyecto-habitos-sueno-mamiferos/
│
├── datos/
│   └── datos.csv
│
├── notebook_eda.ipynb
├── README.md
├── INFORME_ENTREGA.md
├── CHECKLIST_INICIAL.md
└── ...
```

La estructura anterior es una referencia de organización. Los nombres de archivos deben coincidir con los que finalmente se suban al repositorio.

## Cómo ejecutar el proyecto

1. Clona el repositorio:

   ```bash
   git clone URL_DEL_REPOSITORIO
   ```

2. Accede a la carpeta del proyecto:

   ```bash
   cd proyecto-habitos-sueno-mamiferos
   ```

3. Instala las librerías necesarias:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Inicia Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Abre el notebook y ejecuta las celdas en orden.

Asegúrate de mantener el archivo `datos/datos.csv` en la ruta esperada por el notebook.

## Conclusiones

El análisis muestra diferencias importantes entre las especies registradas tanto en el tiempo de sueño como en sus características físicas. El sueño total presenta un valor central cercano a las diez horas diarias, mientras que la masa corporal muestra una gran asimetría, por lo que la mediana es más adecuada que la media para resumirla.

Para elaborar materiales de divulgación, se recomienda priorizar las variables con mayor cobertura, indicar las unidades de medida y mostrar el número de registros utilizados en cada resultado. Las variables con una proporción elevada de datos ausentes deben presentarse con las debidas advertencias.

Los resultados deben entenderse como una descripción del conjunto `msleep` analizado, no como una conclusión universal sobre todos los mamíferos.

## Autoría

**Autor/a:** [Batmancito02]  
**Proyecto:** Análisis exploratorio de datos — Hábitos de sueño de mamíferos  
**Fuente de datos:** `msleep`, paquete `ggplot2`
