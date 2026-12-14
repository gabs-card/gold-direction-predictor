# ¿Se puede predecir la dirección diaria del oro?

Experimento de predicción con **futuros del oro (GC=F)** y variables macroeconómicas. La pregunta: **¿sube o no sube el cierre de mañana?**

**Resultado corto:** con estas variables y modelos **no hay ventaja predictiva sobre la estrategia ingenua "siempre sube"**. El valor del proyecto está en la metodología: se evitó la fuga de información, se validó en el tiempo y se reportó el resultado negativo con honestidad.

## Datos

- Precios del oro (`GC=F`) desde 2014 vía `yfinance`: 3,225 registros.
- Series de FRED: tasa real a 10 años (`DFII10`), inflación implícita a 10 y 5 años (`T10YIE`, `T5YIE`), índice del dólar (`DTWEXBGS`) y VIX (`VIXCLS`).
- 12 variables predictoras: retornos y volatilidad del oro, brecha frente a medias móviles, cambios en tasas, dólar y VIX.
- Objetivo: `target_up = 1` si el cierre siguiente es mayor que el actual.

## Metodología

- **Split cronológico** (nunca aleatorio): 70% entrenamiento, 15% validación, 15% test (2024-11-27 a 2026-10-27).
- **Referencias para comparar**: accuracy de "siempre sube" y Brier score de la probabilidad base.
- **Modelos**: regresión logística y una red LSTM sobre secuencias de 30 días.
- **Walk-forward** con `TimeSeriesSplit` para comparar cuatro alineaciones de las variables (actual, un rezago adicional, +5 y +10 sesiones), sin tocar el test.
- Se congeló el candidato elegido (variables macro con un rezago) **antes** de evaluar en test, y se excluyó la última observación de validación porque su etiqueta dependía del primer cierre del test.

## Resultado final en test (481 sesiones)

| Métrica | Modelo | Referencia |
|---|---|---|
| Accuracy | 0.545 | 0.551 (siempre sube) |
| Brier score | 0.2484 | 0.2485 (probabilidad base) |
| ROC-AUC | 0.497 | 0.500 (azar) |
| Balanced accuracy | 0.503 | 0.500 |

El modelo prácticamente siempre predice "sube" (recall de 0.92 en esa clase), y por eso iguala a la referencia sin superarla.

## Conclusión

Los cambios diarios de tasas reales, inflación implícita, dólar y VIX no bastan para anticipar la dirección del oro al día siguiente. Esto es coherente con la idea de que los mercados líquidos incorporan esa información muy rápido. Un siguiente paso razonable sería cambiar el horizonte (semanal) o la pregunta (predecir volatilidad en vez de dirección).

> Este proyecto es educativo y **no es una recomendación de inversión**.

## Cómo ejecutarlo

Ejecuta `Predictor.ipynb` en orden (necesita conexión a internet para descargar los datos).

```bash
pip install yfinance pandas numpy matplotlib scikit-learn tensorflow
```

## Tecnologías

Python · pandas · scikit-learn · TensorFlow/Keras · yfinance · matplotlib
