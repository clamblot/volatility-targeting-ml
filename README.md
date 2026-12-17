# Volatility Targeting con Machine Learning

## ¿Predecir mejor la volatilidad permite construir una mejor cartera?

Proyecto de Finanzas Cuantitativas de la Licenciatura en Ciencias de Datos, Facultad de Ciencias Exactas y Naturales, Universidad de Buenos Aires (FCEN-UBA), 2026.

**Integrantes:** Julieta Valdez, Camila Lamblot y Nicole Lamblot.

## Descripción

El proyecto estudia si es posible anticipar la volatilidad del S&P 500 para el mes siguiente utilizando información disponible al cierre del mes actual. Luego, evalúa si esas predicciones permiten mejorar una estrategia de asignación dinámica entre acciones y bonos mediante *volatility targeting*.

El análisis distingue dos objetivos:

1. **Precisión predictiva:** evaluar qué modelo estima mejor la volatilidad futura fuera de muestra.
2. **Desempeño financiero:** analizar si una mejor predicción se traduce en una cartera con una relación riesgo-retorno más favorable.

El objetivo no es predecir la dirección del mercado, sino estimar la volatilidad futura y utilizar esa estimación para ajustar la exposición a acciones.

## Datos

Se utilizan datos diarios que luego se transforman a frecuencia mensual.

| Serie | Uso | Fuente |
|---|---|---|
| SPY | ETF de acciones que replica el S&P 500; precios y retornos | [Yahoo Finance](https://finance.yahoo.com/quote/SPY/) |
| IEF | ETF de bonos del Tesoro estadounidense | [Yahoo Finance](https://finance.yahoo.com/quote/IEF/) |
| VIX (`^VIX`) | Indicador de volatilidad implícita del mercado | [Yahoo Finance](https://finance.yahoo.com/quote/%5EVIX/) |
| DTB3 | Tasa de Treasury Bill estadounidense a 3 meses, utilizada como aproximación de la tasa libre de riesgo | [FRED](https://fred.stlouisfed.org/series/DTB3) |

- **Período de datos:** enero de 2003 a septiembre de 2026.
- **Frecuencia original:** diaria.
- **Frecuencia de análisis:** mensual.
- **Muestra:** 273 observaciones mensuales luego de construir las variables.
- **Evaluación fuera de muestra:** 153 predicciones mensuales.

Los datos se descargan desde Yahoo Finance y FRED al ejecutar el notebook. Por lo tanto, se requiere conexión a internet. No se incluyen archivos de datos descargados en el repositorio.

## Construcción de variables

La variable objetivo es la volatilidad realizada (*Realized Volatility*, RV) de SPY durante el mes siguiente, anualizada a partir del desvío estándar de los retornos logarítmicos diarios:

\[
RV_m = sd(r_d \text{ del mes }m)\sqrt{252}
\]

Las variables predictivas utilizan información disponible al cierre del mes actual:

- Volatilidad realizada de SPY de los últimos 1, 3 y 12 meses.
- Nivel del VIX.
- Retorno mensual de SPY.
- *Drawdown* de SPY respecto de su máximo histórico acumulado.

Los modelos HAR y Random Forest predicen el logaritmo de la volatilidad realizada para reducir el efecto de su asimetría.

## Modelos y validación

Se comparan cuatro enfoques:

| Modelo | Variables | Descripción |
|---|---|---|
| Naive | RV del último mes | Utiliza la volatilidad del mes actual como predicción del mes siguiente. |
| HAR | Log RV de 1, 3 y 12 meses | Regresión lineal con distintos horizontes de volatilidad histórica. |
| HAR + VIX | Log RV de 1, 3 y 12 meses y log VIX | Extiende el modelo HAR incorporando volatilidad implícita. |
| Random Forest | Las seis variables predictivas | Bosque de 300 árboles, profundidad máxima 5 y mínimo de 5 observaciones por hoja. |

La evaluación utiliza validación *walk-forward* con ventana expansiva. El primer entrenamiento comprende 120 meses; luego se predice el mes siguiente, se incorpora la nueva observación y se repite el procedimiento. De esta manera, cada predicción utiliza únicamente información disponible hasta ese momento.

El desempeño predictivo se mide mediante MAE, RMSE y \(R^2\), calculados sobre el período fuera de muestra.

## Estrategia de inversión

A partir de la predicción de volatilidad del mes siguiente, se determina el peso asignado a SPY:

\[
w_{SPY,t} = \min\left(1,\frac{\sigma^*}{\widehat{\sigma}_{t+1}}\right),
\qquad
w_{IEF,t}=1-w_{SPY,t}
\]

donde \(\sigma^*\) es la volatilidad objetivo. El caso base utiliza un objetivo del 12%.

La estrategia es *long-only* y no utiliza apalancamiento: la exposición a SPY está limitada al 100% y el capital restante se asigna a IEF. Los pesos decididos al cierre del mes \(t\) se aplican a los retornos del mes \(t+1\).

El backtest descuenta costos de transacción del 0,10% multiplicados por el *turnover* de la cartera. Se comparan las estrategias dinámicas con SPY (*buy and hold*) y una cartera estática 60/40 de SPY e IEF.

También se analiza la sensibilidad a distintos objetivos de volatilidad (10%, 12% y 15%) y costos de transacción (0%, 0,10% y 0,25%).

## Resultados

### Predicción de volatilidad fuera de muestra

| Modelo | MAE | RMSE | \(R^2\) |
|---|---:|---:|---:|
| Naive | 0,058 | 0,098 | -0,08 |
| HAR | 0,049 | 0,086 | 0,17 |
| **HAR + VIX** | **0,044** | **0,073** | **0,40** |
| Random Forest | 0,045 | 0,079 | 0,30 |

El modelo HAR + VIX obtiene el menor error predictivo. La incorporación del VIX mejora el desempeño del modelo HAR, mientras que Random Forest no logra superar al modelo lineal que incorpora esta variable.

### Desempeño de las carteras

Caso base: volatilidad objetivo del 12% y costos de transacción del 0,10%. Los retornos son anualizados y las métricas de cartera se calculan netas de costos.

| Estrategia | Retorno anual | Sharpe | Máximo drawdown |
|---|---:|---:|---:|
| SPY (*buy and hold*) | **13,6%** | **0,828** | -23,9% |
| Volatility Targeting — Naive | 10,5% | **0,799** | **-20,7%** |
| Volatility Targeting — HAR | 10,6% | 0,760 | -21,4% |
| Volatility Targeting — HAR + VIX | 10,4% | 0,779 | -23,2% |
| Volatility Targeting — Random Forest | 10,2% | 0,751 | -22,6% |
| Cartera estática 60/40 | 8,9% | 0,760 | -20,5% |

### Principales conclusiones

- **Mejor predicción:** HAR + VIX obtiene el menor MAE y RMSE fuera de muestra.
- **Mejor estrategia dinámica:** Volatility Targeting con el modelo Naive alcanza el mayor Sharpe entre las estrategias dinámicas evaluadas.
- **Mejor desempeño general:** SPY *buy and hold* obtiene el mayor Sharpe y el mayor retorno anualizado en el período analizado.
- **Reducción del riesgo:** algunas estrategias de *volatility targeting* reducen el máximo drawdown respecto de SPY, aunque a costa de un menor retorno.

Los resultados muestran que una menor precisión predictiva no necesariamente implica una peor decisión de inversión. La regla de asignación, el límite máximo de exposición a SPY y la velocidad de reacción de cada modelo también influyen en el desempeño de la cartera.

## Estructura del repositorio

```text
volatility-targeting-ml/
├── README.md
├── .gitignore
├── requirements.txt
├── volatility_targeting_ml.ipynb
└── volatility_targeting_ml_poster.pdf
```

- **`volatility_targeting_ml.ipynb`:** descarga y procesamiento de datos, análisis exploratorio, construcción de variables, entrenamiento y evaluación de modelos, backtesting y análisis de robustez.
- **`volatility_targeting_ml_poster.pdf`:** póster de investigación con la motivación, metodología, resultados y conclusiones.
- **`requirements.txt`:** dependencias necesarias para ejecutar el notebook.

## Cómo ejecutar el proyecto

1. Descargar o clonar el repositorio.
2. Instalar las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Abrir `volatility_targeting_ml.ipynb` en Jupyter Notebook o JupyterLab.
4. Ejecutar las celdas en orden, desde el principio.

Se requiere conexión a internet para descargar los datos de Yahoo Finance y FRED. No se necesitan claves de API.

## Limitaciones

- El período de evaluación fuera de muestra comprende 153 meses y no incluye la crisis financiera de 2008, que forma parte de los datos históricos utilizados para el entrenamiento.
- Las diferencias entre los ratios de Sharpe no fueron sometidas a pruebas de significancia estadística; por lo tanto, no puede afirmarse que sean estadísticamente distintas.
- Los costos de transacción y la aproximación mensual de la tasa libre de riesgo son supuestos simplificadores.
- El análisis se limita a dos ETFs y a una regla específica de *volatility targeting*. Los resultados podrían cambiar con otros activos, restricciones o períodos de mercado.
- Los datos históricos de Yahoo Finance y FRED pueden ser revisados por sus proveedores. Aunque el período de análisis está delimitado, una nueva descarga podría producir pequeñas diferencias en los resultados.

## Descargo de responsabilidad

Este proyecto fue realizado con fines académicos y educativos. Los resultados no constituyen asesoramiento financiero ni una recomendación de compra o venta de instrumentos financieros.
