# Informe individual — Hábitos de sueño de mamíferos

**Autor/a:** [Fernando López]  
**Fecha:** 08/12/2026  
**Versión de los datos:** `datos/datos.csv` — conjunto `msleep` de `ggplot2`

## 1. Problema de negocio

El objetivo es describir los hábitos de sueño y algunas características físicas de las especies de mamíferos incluidas en el conjunto de datos, para ayudar al equipo de divulgación zoológica a preparar fichas informativas y comparativas.

La pregunta que guía el análisis es: **¿qué representa un sueño habitual en este conjunto y qué medidas tienen suficiente cobertura para publicarse?**

El análisis permite describir las especies registradas, comparar sus horas de sueño y señalar qué variables cuentan con información suficiente. No pretende establecer causas ni representar a todos los mamíferos existentes.

## 2. Unidad de observación y alcance

El conjunto contiene **83 filas y 11 variables**. Cada fila representa un registro de una especie o taxón de mamífero, identificado principalmente mediante `name` (nombre común) y `genus` (género). Hay 83 nombres distintos y no se detectan filas duplicadas.

Por tanto, una fila no representa un ejemplar individual de zoológico ni una medición repetida de un mismo animal. Los resultados describen los registros de especies incluidos en este conjunto.

El análisis no permite:
- Generalizar automáticamente los resultados a todos los mamíferos.
- Estimar la variabilidad entre individuos de una misma especie.
- Afirmar que una característica —por ejemplo, la masa corporal o la alimentación— cause más o menos horas de sueño.
- Comparar de forma concluyente variables con muchos datos ausentes sin advertir la reducción de la muestra.

## 3. Calidad de datos

### Completitud

| Variable | Datos válidos | Ausentes | Ausentes (%) |
|---|---:|---:|---:|
| `name` | 83 | 0 | 0,00 % |
| `genus` | 83 | 0 | 0,00 % |
| `vore` | 76 | 7 | 8,43 % |
| `order` | 83 | 0 | 0,00 % |
| `conservation` | 54 | 29 | 34,94 % |
| `sleep_total` | 83 | 0 | 0,00 % |
| `sleep_rem` | 61 | 22 | 26,51 % |
| `sleep_cycle` | 32 | 51 | 61,45 % |
| `awake` | 83 | 0 | 0,00 % |
| `brainwt` | 56 | 27 | 32,53 % |
| `bodywt` | 83 | 0 | 0,00 % |

Las variables completas son `name`, `genus`, `order`, `sleep_total`, `awake` y `bodywt`. Las mayores limitaciones de cobertura se encuentran en `sleep_cycle` (61,45 % de ausencias), `conservation` (34,94 %), `brainwt` (32,53 %) y `sleep_rem` (26,51 %).

### Plausibilidad y anomalías

- La suma de `sleep_total` y `awake` se sitúa entre **24 y 24,05 horas**. La media es 24,001 horas y la desviación típica es aproximadamente 0,008 horas. Es coherente, con pequeñas diferencias de redondeo, con las 24 horas del día.
- No hay registros en los que `sleep_rem` supere a `sleep_total`.
- Las masas no presentan valores negativos. El mínimo de `brainwt` es 0,00014 kg y el de `bodywt` es 0,005 kg.
- No se detectan filas duplicadas.
- Los valores muy altos de masa corporal o cerebral se consideran posibles valores extremos, no errores confirmados. No deben eliminarse sin una comprobación adicional.
- Los valores ausentes se mantienen como ausentes. En particular, la falta de `brainwt` no debe interpretarse como una masa cerebral igual a cero.

**Decisiones:** conservar los valores originales, no imputar ni eliminar ausencias y comunicar siempre el número de observaciones disponibles. Antes de publicar, conviene verificar los registros extremos y la documentación original de las variables.

## 4. Clasificación NOIR

| Variable | Escala NOIR | Justificación | Resumen apropiado |
|---|---|---|---|
| `name` | Nominal | Nombre común que identifica el registro. | Frecuencias o listado; no tiene sentido calcular media. |
| `genus` | Nominal | Género taxonómico. | Frecuencias y número de categorías. |
| `vore` | Nominal | Tipo de alimentación: herbívoro, omnívoro, carnívoro o insectívoro. | Frecuencias y porcentajes sobre datos válidos. |
| `order` | Nominal | Orden taxonómico. | Frecuencias y porcentajes. |
| `conservation` | Nominal, con advertencia | Mezcla categorías de riesgo con `domesticated` y `cd`; no toda la variable forma una jerarquía única. | Frecuencias por categoría y porcentaje de ausencias. |
| `sleep_total` | Razón | Horas de sueño total al día; cero significa ausencia de tiempo de sueño. | Media, mediana, moda, desviación típica, rango e IQR. |
| `sleep_rem` | Razón | Horas de sueño REM. | Media, mediana, desviación típica, rango e IQR, indicando n. |
| `sleep_cycle` | Razón | Duración del ciclo de sueño expresada en horas en el conjunto. | Media, mediana, desviación típica, rango e IQR, indicando n. |
| `awake` | Razón | Horas despierto al día. | Media, mediana, desviación típica, rango e IQR. |
| `brainwt` | Razón | Masa cerebral en kilogramos. | Media y mediana, desviación típica, rango e IQR; indicar n y asimetría. |
| `bodywt` | Razón | Masa corporal en kilogramos. | Media y mediana, desviación típica, rango e IQR; indicar n y asimetría. |

No se han identificado variables ordinales puras en la clasificación utilizada. En `conservation`, LC, NT, VU y EN pueden sugerir niveles de riesgo ordenables, pero `domesticated` no es un nivel de riesgo y `cd` pertenece a otra clasificación. Por ello, la variable completa se trata como nominal, sin imponer una jerarquía artificial.

## 5. EDA univariante

### Cualitativas

**Tipo de alimentación (`vore`).** Hay 76 registros válidos y 7 ausentes. Sobre los 76 válidos:
- Herbívoros (`herbi`): 32 (42,1 %).
- Omnívoros (`omni`): 20 (26,3 %).
- Carnívoros (`carni`): 19 (25,0 %).
- Insectívoros (`insecti`): 5 (6,6 %).

Predominan los herbívoros dentro de los registros disponibles. Los porcentajes se calculan sobre 76 datos válidos, no sobre las 83 filas.

**Orden taxonómico (`order`).** La variable está completa (83 registros). Rodentia es el orden más frecuente, con 22 registros (26,5 %); Carnivora y Primates aparecen con 12 registros cada uno (14,5 % cada uno). Los demás órdenes presentan frecuencias inferiores y algunos cuentan con un único registro. Estas frecuencias describen la composición del conjunto, no la proporción real de órdenes entre todos los mamíferos.

**Estado de conservación (`conservation`).** Hay 54 registros válidos y 29 ausentes (34,94 %). Entre los valores registrados aparecen `lc` (27), `domesticated` (10), `vu` (7), `nt` (4), `en` (4) y `cd` (2). Debido a que se combinan categorías de distinta naturaleza, no debe resumirse la variable como una escala ordinal única.

### Cuantitativas

Las horas se expresan en horas por día, salvo `sleep_cycle`, que representa la duración del ciclo en horas según la variable del conjunto. Las masas se expresan en kilogramos.

| Variable | n | Media | Mediana | Desv. típica | Mínimo | Q1 | Q3 | Máximo | Rango | IQR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `sleep_total` (h/día) | 83 | 10,434 | 10,100 | 4,450 | 1,900 | 7,850 | 13,750 | 19,900 | 18,000 | 5,900 |
| `sleep_rem` (h) | 61 | 1,875 | 1,500 | 1,298 | 0,100 | 0,900 | 2,400 | 6,600 | 6,500 | 1,500 |
| `sleep_cycle` (h) | 32 | 0,440 | 0,333 | 0,359 | 0,117 | 0,183 | 0,579 | 1,500 | 1,383 | 0,396 |
| `awake` (h/día) | 83 | 13,567 | 13,900 | 4,452 | 4,100 | 10,250 | 16,150 | 22,100 | 18,000 | 5,900 |
| `brainwt` (kg) | 56 | 0,282 | 0,0124 | 0,976 | 0,00014 | 0,0029 | 0,1255 | 5,712 | 5,712 aprox. | 0,1226 |
| `bodywt` (kg) | 83 | 166,136 | 1,670 | 786,840 | 0,005 | 0,174 | 41,750 | 6654,000 | 6653,995 | 41,576 |

**Sueño total.** La media es 10,43 horas al día y la mediana 10,10. La proximidad entre ambas medidas sugiere que el centro de la distribución no está muy desplazado, aunque hay diferencias amplias entre especies: de 1,9 a 19,9 horas. La moda es 12,5 horas. La desviación típica es 4,45 horas y el IQR 5,90 horas.

**Horas despierto.** La media es 13,57 horas y la mediana 13,90. La mitad central de los registros se encuentra entre 10,25 y 16,15 horas. La desviación típica es 4,45 horas y no se identifican valores extremos mediante la regla de 1,5 × IQR.

**Sueño REM y ciclo de sueño.** Sus resúmenes se calculan sobre 61 y 32 registros, respectivamente. La cobertura limitada —especialmente en `sleep_cycle`— obliga a presentar el tamaño muestral junto a cualquier cifra y a evitar generalizaciones al conjunto completo.

**Masa corporal.** La media (166,14 kg) es muy superior a la mediana (1,67 kg), lo que refleja una distribución fuertemente asimétrica hacia la derecha. Un pequeño número de especies de gran tamaño eleva la media. La mediana es más representativa del centro de estos registros. La moda es 1,10 kg.

**Masa cerebral.** La media (0,2816 kg) también supera ampliamente a la mediana (0,0124 kg), lo que indica asimetría positiva. Solo hay 56 datos válidos, por lo que el resumen no representa a las 83 especies por igual.

## 6. Gráficos

El notebook incluye los siguientes gráficos univariantes:

1. **Histograma del sueño total:** muestra la distribución de las horas de sueño al día e incorpora líneas para la media (10,43 h) y la mediana (10,10 h). Permite apreciar la variabilidad entre especies.
2. **Histograma de masa corporal en escala lineal:** muestra la concentración de registros de menor masa y la influencia de los valores muy altos. La escala lineal dificulta distinguir la zona de masas pequeñas.
3. **Histograma de masa corporal en escala logarítmica:** facilita visualizar conjuntamente masas muy pequeñas y muy grandes. La diferencia entre media y mediana evidencia la asimetría hacia la derecha.
4. **Gráfico de barras de `vore`:** compara las frecuencias de las categorías de alimentación. Debe leerse considerando que hay 7 registros ausentes y que las frecuencias válidas suman 76.
5. **Diagrama de cajas de `awake`:** representa mediana, cuartiles y dispersión de las horas despierto. Q1 es 10,25 h, la mediana 13,90 h y Q3 16,15 h; no se detectan valores extremos con la regla del IQR.
6. **Histograma de `brainwt` en escala logarítmica:** muestra la distribución de la masa cerebral para los 56 registros disponibles. La media (0,2816 kg) queda muy por encima de la mediana (0,0124 kg), señal de asimetría positiva. La escala logarítmica permite apreciar mejor la amplitud de valores.

Los gráficos usan frecuencias o unidades en sus ejes y escalas acordes con las magnitudes. Para su publicación deben conservarse títulos, etiquetas y leyendas, y señalar el número de datos válidos cuando haya ausencias.

## 7. Hallazgos principales

**Hallazgo 1:** En las 83 especies registradas, el sueño total tiene cobertura completa y una media de 10,43 horas diarias (mediana: 10,10), pero presenta variabilidad entre especies, con valores entre 1,9 y 19,9 horas.

**Hallazgo 2:** La masa corporal presenta una gran asimetría: la media es 166,14 kg y la mediana 1,67 kg. Los valores elevados de especies como el elefante africano (6.654 kg) influyen fuertemente en la media.

**Hallazgo 3:** La cobertura no es igual para todas las medidas. `sleep_cycle` solo tiene 32 datos válidos (38,55 % del conjunto), `brainwt` 56 (67,47 %) y `sleep_rem` 61 (73,49 %). En cambio, `sleep_total`, `awake` y `bodywt` están completos.

## 8. Recomendación y límites

**Recomendación prudente:** utilizar el conjunto como apoyo para fichas comparativas de divulgación, priorizando `sleep_total`, `awake` y `bodywt`, que cuentan con 83 registros. Para variables asimétricas, como `bodywt` y `brainwt`, presentar la mediana junto a la media. Para `sleep_rem`, `sleep_cycle`, `brainwt`, `vore` y `conservation`, indicar siempre el número de datos válidos y el porcentaje de ausencias. Mantener los valores extremos hasta verificar su validez y evitar afirmaciones causales.

**Limitaciones y datos que faltan:**
- La muestra contiene 83 registros y no se demuestra que sea representativa de todos los mamíferos.
- No hay datos individuales ni medidas repetidas por especie.
- `sleep_cycle` tiene 51 ausencias; `conservation`, 29; `brainwt`, 27; `sleep_rem`, 22; y `vore`, 7.
- No se ha realizado un análisis de relaciones entre variables ni una prueba inferencial; por tanto, no se pueden afirmar asociaciones ni causalidad.
- Los posibles valores extremos requieren validación con la fuente original antes de decidir si son errores.
- Conviene confirmar en la documentación original las definiciones y unidades de todas las variables antes de publicar la ficha científica.

## 9. Control de versiones

El notebook muestra un desarrollo por etapas: definición del problema y unidad de observación; inspección de calidad; clasificación NOIR; análisis de categorías; tendencia central; dispersión y valores extremos; gráficos univariantes; y ficha científica final.

La siguiente iteración debería:
1. Corregir el cálculo de la cobertura en la celda de dispersión: se utiliza `df[variables].count` sin paréntesis, por lo que se muestra un método en lugar del número de datos válidos. Debe utilizarse `df[variables].count()`.
2. Revisar la ejecución completa del notebook desde el principio y confirmar que todas las salidas se generan correctamente.
3. Verificar las unidades y definiciones en la documentación original de `msleep`.
4. Comprobar los posibles valores extremos con la fuente original.
5. Registrar los cambios mediante commits progresivos si el proyecto utiliza control de versiones.

**Nota:** el notebook incluye una ficha científica y análisis por etapas, pero no aporta evidencia de commits realizados. No se afirma que existan.
