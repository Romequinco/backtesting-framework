<div align="center">

# Backtesting de una estrategia momentum sobre el S&P 500

**Momentum al estilo MSCI con rebalanceo mensual y costes reales: CAGR del 10,93 % frente al 13,88 % del SPY (2015–2026, en backtest), y percentil 99,98 frente a 25 millones de carteras aleatorias**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![Estado](https://img.shields.io/badge/estado-entregado-2B6CB0)

Máster MIAX · Diseño de Algoritmos de Inversión y Backtesting Avanzado · Febrero 2026<br>
Óscar Romero Quincoces

[**Comparativa y métricas**](notebooks/05_Comparativa_Metricas.ipynb) · [**Motor de backtesting**](notebooks/04_Ejecucion_Costes.ipynb) · [Enunciado (PDF)](docs/Tarea.%20Dise%C3%B1o%20de%20algoritmos%20y%20Backtesting%20Avanzado.pdf)

</div>

> **EN** — Monthly MSCI-style momentum strategy (top 20 S&P 500 stocks by 6- and 12-month z-scored momentum) backtested 2015–2026 with realistic costs.
> In-sample CAGR 10.93 % vs 13.88 % for SPY; it beats 99.98 % of 25 million random "monkey" portfolios, mostly because they pay full-rebalance costs.

---

<p align="center"><img src="docs/img/rentabilidad_acumulada_vs_spy.png" width="100%" alt="Rentabilidad acumulada de la estrategia frente al SPY"></p>
<p align="center"><sub>Rentabilidad acumulada de la estrategia (verde) frente al SPY (azul), enero 2015 – enero 2026.</sub></p>

## En una frase

> Cada fin de mes se eligen los **20 valores del S&P 500 con más momentum** (media de los z-scores a 6 y 12 meses,
> con un mes de retardo) y se reparten al 5 %. Con comisiones del 0,23 % la estrategia **gana un 212 % pero queda por
> debajo del SPY** (+318 %), con más volatilidad y más caída máxima. Frente a carteras aleatorias, en cambio, queda
> en el percentil 99,98.

## Resultados

Backtest del 30/01/2015 al 30/01/2026 (133 rebalanceos), capital inicial de 250.000 $. Todo es **dentro de muestra**:
los parámetros vienen fijados por el enunciado y no se optimizan, pero no hay periodo de validación separado.

| Métrica | **Estrategia** | SPY (referencia) |
|---|---:|---:|
| Capital final | **780.904 $** | 1.044.491 $ |
| Retorno total | **+212,36 %** | +317,80 % |
| CAGR | **10,93 %** | 13,88 % |
| Volatilidad anual | 20,61 % | 14,90 % |
| Sharpe (rf = 2 %) | 0,51 | 0,74 |
| Sortino | 0,21 | 0,29 |
| Máximo drawdown | −32,54 % | −25,48 % |
| Beta | 1,10 | 1,01 |
| Alpha | 0,29 | 1,75 |

**Test de Monte Carlo («monos»).** 25.000.000 carteras que cada mes compran 20 valores elegibles al azar, con
rebalanceo completo y el mismo coste:

| | CAGR |
|---|---:|
| Media de los monos | 4,54 % |
| Percentil 95 | 7,49 % |
| Percentil 99 | 8,75 % |
| **Estrategia** | **10,93 % (percentil 99,98)** |

<table>
<tr>
<td width="50%"><img src="docs/img/montecarlo_cagr_monos.png" alt="Distribución del CAGR de los monos"><br><sub><b>Monte Carlo.</b> CAGR de los 25 millones de monos frente a la estrategia (línea roja).</sub></td>
<td width="50%"><img src="docs/img/retornos_anuales_vs_spy.png" alt="Retornos anuales frente al SPY"><br><sub><b>Recurrencia.</b> Retorno anual de la estrategia frente al del SPY; los puntos bajo la diagonal son años peores que el índice.</sub></td>
</tr>
</table>

**Claves**

- La estrategia no bate al SPY: más volatilidad (20,6 % frente a 14,9 %) y peor Sharpe (0,51 frente a 0,74).
- Las comisiones pesan mucho: 122.079 $ en 3.372 operaciones, el 48,83 % del capital inicial.
- El rebalanceo inteligente (mantener lo que sigue en cartera y solo ajustar si la desviación supera 250 $) reduce
  las operaciones un 36,6 % (5.320 → 3.372) y ahorra unos 70.525 $ de costes.
- El percentil 99,98 frente a los monos se explica en buena parte por los costes: los monos rotan toda la cartera
  cada mes y pagan un 0,46 % por rebalanceo (análisis en el notebook 05).

## Cómo funciona

```mermaid
flowchart LR
    A["01 · Carga<br/>S&P 500 + SPY"] --> B["02 · EDA y preparación<br/>formato WIDE, retornos,<br/>máscara de elegibilidad"]
    B --> C["03 · Estrategia<br/>z-score R_6 y R_12,<br/>top 20 + 10 reservas"]
    C --> D["04 · Backtest<br/>venta OPEN, compra CLOSE,<br/>0,23 % (mín. 23 $)"]
    D --> E["05 · Comparativa<br/>métricas, SPY,<br/>Monte Carlo"]
```

1. **Universo:** valores que han estado en el S&P 500 durante los últimos 13 meses (`eligibility_mask`, solo con
   información hasta t−1).
2. **Señal:** retornos logarítmicos de t−13 a t−1 (R_12) y de t−7 a t−1 (R_6), estandarizados dentro del universo de
   cada mes; el score es la media de los dos z-scores.
3. **Cartera:** los 20 primeros al 5 %, rebalanceo el último día hábil de cada mes. Se guardan 10 reservas para
   sustituir valores que dejen de cotizar.
4. **Ejecución:** ventas al precio OPEN y compras al CLOSE del día de rebalanceo; comisión del 0,23 % con un mínimo de
   23 $ por orden. Si un valor deja de cotizar, se vende al CLOSE y el efectivo espera al siguiente rebalanceo.
5. **Evaluación:** métricas frente al SPY y test de Monte Carlo vectorizado (lotes de 250.000 simulaciones).

El flujo usa formato WIDE (fechas × tickers) para operar de forma vectorizada:

```
[01_Carga_Datos] → datos/raw/ (sp500_history.parquet, spy_data.parquet)
         ↓
[02_EDA_Preparacion] → datos/processed/ (formato WIDE: fechas × tickers)
         ↓
[03_Implementacion_Estrategia] → datos/processed/ (selecciones_mensuales.csv: top 20)
         ↓
[04_Ejecucion_Costes] → datos/backtest/ (equity_curve.parquet, trades.csv)
         ↓
[05_Comparativa_Metricas] → métricas, Monte Carlo (25M monos), visualizaciones, análisis crítico
```

## Reproducir

```bash
pip install pandas numpy pyarrow yfinance matplotlib seaborn scipy jupyterlab
jupyter lab notebooks/
```

- Los notebooks ya están ejecutados y se leen en GitHub. Si se relanzan, hay que hacerlo en orden (01 → 05).
- `sp500_history.parquet` supera el límite de GitHub y no está en el repositorio: se descarga del enlace del
  enunciado y se coloca en `datos/raw/`. El SPY se descarga con `yfinance`.
- Los ficheros `.parquet` intermedios no se versionan; se regeneran al ejecutar los notebooks.
- El Monte Carlo completo (25 millones de simulaciones) tarda unas 6 horas en CPU.

## Estructura

```
backtesting-framework/
├── notebooks/
│   ├── 01_Carga_Datos.ipynb            # S&P 500 histórico + SPY
│   ├── 02_EDA_Preparacion.ipynb        # formato WIDE, retornos mensuales, elegibilidad
│   ├── 03_Implementacion_Estrategia.ipynb  # scores de momentum y selección mensual
│   ├── 04_Ejecucion_Costes.ipynb       # motor de backtesting con costes y delistings
│   └── 05_Comparativa_Metricas.ipynb   # métricas, SPY, Monte Carlo y análisis crítico
├── datos/
│   ├── raw/                            # spy_data.parquet (sp500_history.parquet se descarga aparte)
│   ├── processed/                      # selecciones_mensuales.csv, rebalance_dates.csv, ticker_metadata.csv
│   └── backtest/                       # trades.csv
├── docs/
│   ├── img/                            # figuras del README (extraídas del notebook 05)
│   ├── Tarea. Diseño de algoritmos y Backtesting Avanzado.pdf
│   ├── pdf_text.txt                    # texto del enunciado
│   ├── MonteCarlo_Monos_enunciado.ipynb
│   └── RESUMEN_COMPLETO_PROYECTO_DESACTUALIZADO.md
└── LICENSE
```

## Créditos y licencia

Óscar Romero Quincoces. Enunciado y datos del S&P 500 facilitados por el máster MIAX. Licencia MIT.

Proyecto académico: los resultados son de un backtest histórico y no constituyen una recomendación de inversión.

<details>
<summary>Notas de la entrega</summary>

**Entregables.** Los notebooks principales están en `notebooks/` y deben ejecutarse, si se desea, en orden secuencial
(01 a 05); si no, ya están correctamente ejecutados. Los resultados del backtesting están en `datos/backtest/` y los
datos procesados intermedios, en `datos/processed/` (selecciones mensuales, retornos precalculados, máscara de
elegibilidad). El documento de la tarea es `docs/Tarea. Diseño de algoritmos y Backtesting Avanzado.pdf`.

**Contexto.** La práctica implementa una estrategia de momentum para el universo del S&P 500 con una metodología
adaptada de MSCI. Selecciona mensualmente los 20 activos con mayor momentum (señales de 6 y 12 meses) y ejecuta un
backtesting completo desde 2015 hasta la actualidad, con costes de transacción realistas (0,23 % por operación). El
análisis incluye métricas de rendimiento, un test de robustez de Monte Carlo con 25 millones de simulaciones y una
evaluación crítica de los resultados (sesgo de supervivencia, look-ahead, overfitting y realismo del rebalanceo).

**Resumen detallado.** `docs/RESUMEN_COMPLETO_PROYECTO_DESACTUALIZADO.md` describe cada notebook paso a paso; algunas
cifras pueden no coincidir con la versión final.

</details>
