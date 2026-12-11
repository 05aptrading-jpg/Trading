# Estrategia Crypto Hedge Agent — Trading Latino estricto

**Documento técnico para revisión**  
Generado: 11 de diciembre de 2026 · Build del dashboard: `2026-12-11f` · Modo operativo: **demo paper trading**

> **Aviso:** este sistema es de análisis, visualización y simulación. **No ejecuta órdenes reales**, no retira fondos y no constituye asesoramiento financiero. Las cifras de la demo son simuladas y no representan resultados de una cuenta real.

[[TOC]]

## 1. Resumen ejecutivo

El sistema analiza tres contratos perpetuos de BingX (`BTCUSDT.P`, `ETHUSDT.P`, `HBARUSDT.P`) con la metodología de **Trading Latino**: EMA 10/55, Squeeze Momentum de LazyBear, ADX(14) con punto clave 23, Perfil de Volumen (VPVR/POC) y una validación de **7 filtros**.

La señal se calcula sobre **velas 4H cerradas**. El 1D se usa solo como **contexto mayor** (F7) y el 1H se recopila como contexto informativo, pero **no participa en el veredicto**. No se usa marco semanal.

Una señal direccional requiere dos condiciones simultáneas:

1. **Al menos 5 de los 7 filtros** a favor.
2. Que el **sesgo** sea alcista o bajista, lo que exige que el momentum (F1) y las EMAs (F3) coincidan.

Si se cumple, el sistema calcula entrada, stop, take profit 2R, tamaño y riesgo con `risk_guard.py`. Todo es **solo lectura**: no hay `create_order` ni endpoints de trading.

| Qué hace | Qué no hace |
|---|---|
| Descarga velas y calcula indicadores | No envía órdenes reales |
| Aplica los 7 filtros y genera LONG/SHORT/ESPERAR | No usa margen real ni claves para operar |
| Dimensiona con margen 50%, 3x y R:R 2 | No garantiza ejecución al precio de la señal |
| Publica dashboard local y GitHub Pages | No es asesoramiento financiero |
| Simula una cuenta demo de $20 | No incluye comisiones, funding ni slippage realista |

## 2. Activos y temporalidades

| Elemento | Valor |
|---|---|
| Activos | `BTCUSDT.P`, `ETHUSDT.P`, `HBARUSDT.P` |
| Exchange | BingX |
| Temporalidad gatillo | **4H** (velas cerradas) |
| Temporalidad de contexto | **1D** (solo F7) |
| Temporalidad informativa | **1H** (se muestra, no decide) |
| Semanal | **No se usa** |
| Mínimo de velas | 60 por temporalidad |
| Límites de descarga | 4H: 300 · 1D: 230 · 1H: 200 |

La vela en curso se descarta: los indicadores solo usan velas cerradas. Esto evita señales que cambian intradía y hace que la señal sea estable durante la vela 4H.

## 3. Flujo de decisión

```text
BingX / ccxt
  ├── 4H cerrado ──► EMA10/55, Squeeze, ADX14, VPVR/POC ──► F1..F6
  ├── 1D cerrado ──► tendencia EMA ───────────────────────► F7 (contexto)
  ├── 1H cerrado ──► tendencia EMA ───────────────────────► informativo
  └── BTC 4H/1D ──► dirección dominante ──────────────────► F7 (confluencia)
                                │
                                ▼
                   7 filtros + sesgo + confianza
                                │
                                ▼
             ¿≥5/7 y F1/F3 alineados? ──no──► ESPERAR
                                │sí
                                ▼
                    LONG / SHORT + plan SL/TP 2R
                                │
                                ▼
             RiskGuard: R:R ≥2, margen 50%, 3x
                                │
                                ▼
        estado + dashboard + Telegram (cooldown 4 h)
                                │
                                ▼
             historial SQLite + rendimiento + demo paper
```

## 4. Datos de mercado

- **Velas:** se obtienen con `ccxt.bingx()` y se recortan a velas cerradas con `_closed_candles()`.
- **Funding y Open Interest:** se consultan por endpoints públicos de BingX. Se muestran en el estado, pero **no puntúan ni filtran**.
- **Contexto BTC:** se calcula en 4H y 1D con caché de 5 minutos. La dirección dominante es la tendencia 1D; si el 1D está en rango, se usa la 4H.
- **Fallback mock:** si la API falla, el sistema genera datos mock y marca `is_mock = true`. La demo **ignora** los pares mock y el historial los excluye por defecto.
- **Datos reales vs mock:** una corrida con mock puede seguir mostrando un veredicto, pero no debe interpretarse como señal operable.

## 5. Indicadores y fórmulas

### 5.1 EMA 10 y EMA 55

Media exponencial con semilla de media simple:

```text
k = 2 / (n + 1)
EMA_n = precio × k + EMA_anterior × (1 − k)
```

La tendencia se etiqueta solo con alineación estricta:

| Condición | Etiqueta |
|---|---|
| Precio > EMA10 > EMA55 | `alcista` |
| Precio < EMA10 < EMA55 | `bajista` |
| Cualquier otra combinación | `rango` |

### 5.2 Squeeze Momentum (estilo LazyBear)

Parámetros: longitud 20, Bollinger 2.0σ, Keltner 1.5 × ATR(20).

```text
basis   = SMA(close, 20)
BB      = basis ± 2.0 × desviación_estándar(close, 20)
KC      = basis ± 1.5 × ATR(20)
squeeze = (BB_inferior > KC_inferior) y (BB_superior < KC_superior)
delta   = close − promedio(mitad_rango(20), SMA(high+low)/2, 20)
momentum = regresión_lineal(delta, 20) evaluada al final
momentum_pct = momentum / precio × 100
```

| Momentum | Color | Sesgo |
|---|---|---|
| > 0 y sube | verde claro | alcista |
| > 0 y baja | verde oscuro | alcista |
| < 0 y baja | rojo oscuro | bajista |
| < 0 y sube | rojo claro | bajista |
| = 0 | neutral | neutral |

### 5.3 ADX(14) de Wilder

Se calcula con suavizado de Wilder, igual que TradingView: +DI, −DI, DX y ADX como media de Wilder del DX.

```text
ADX = media_Wilder(DX, 14)
pendiente = ascendente si ADX > ADX_prev + 0.1
            descendente si ADX < ADX_prev − 0.1
            estacionario en otro caso
```

El punto clave es **23**: por debajo se considera que no hay fuerza de tendencia suficiente.

### 5.4 VPVR / POC

Perfil de volumen simplificado sobre las últimas **50 velas** y **30 bins**:

- Se usan precios de cierre y volumen.
- El rango se divide en 30 bins; el paso se redondea a una cifra significativa.
- El **POC** es el bin con mayor volumen acumulado.
- En 4H, 50 velas equivalen a unos **8,3 días** de historial.

## 6. Los 7 filtros

Todos los filtros se evalúan sobre **4H cerrado**, salvo F7, que usa 4H + 1D + BTC.

| Filtro | Regla exacta | Pasa cuando | Marco |
|---|---|---|---|
| **F1** | Dirección del Squeeze Momentum | `bias` es `alcista` o `bajista` | 4H |
| **F2** | ADX contra el punto clave 23 | `ADX > 23` y pendiente `ascendente` o `descendente` | 4H |
| **F3** | Alineación EMA 10/55 | Precio > EMA10 > EMA55, o Precio < EMA10 < EMA55 | 4H |
| **F4** | Cercanía al POC | Distancia al POC **≤ 1,0 %** | 4H |
| **F5** | Squeeze activo + momentum | Squeeze activo y `abs(momentum_pct) > 0,15 %`, o `abs(momentum_pct) > 0,5 %` | 4H |
| **F6** | Desarrollo de la vela | Squeeze activo y `abs(momentum_pct) < 1,0 %`, o squeeze resuelto con `bias ≠ neutral` | 4H |
| **F7** | Confluencia multi-temporal | 4H con dirección y **sin choque** contra 1D ni contra la dirección dominante de BTC | 4H + 1D + BTC |

### Lectura de los filtros

- **F1 no es una orden:** solo mide la dirección del momentum. Puede ser alcista con precio aún en rango.
- **F2 acepta pendiente descendente** como “fuerza confirmada”. Es una decisión de implementación que conviene revisar: un ADX alto pero cayendo puede indicar agotamiento, no fortaleza.
- **F3 es la estructura:** exige alineación completa; no basta que el precio esté por encima de una EMA.
- **F4 es proximidad al valor:** no indica dirección, solo que el precio está cerca de una zona de volumen relevante.
- **F5 y F6 están correlacionados** con F1: los tres usan el mismo Squeeze. Esto puede sobreponderar el momentum en la cuenta de 7.
- **F6 “resuelto”** pasa con cualquier `bias` no neutral, aunque el squeeze se haya resuelto en contra de la tendencia EMA.
- **F7 es “no conflicto”**, no una alineación triple estricta. Si el 1D está en `rango`, F7 puede pasar con tal de que BTC no vaya en contra de la 4H.

## 7. Sesgo, confianza y veredicto

### 7.1 Sesgo

| Condición | Sesgo |
|---|---|
| F1 alcista **y** F3 alcista | `ALCISTA` |
| F1 bajista **y** F3 bajista | `BAJISTA` |
| Cualquier otra combinación | `RANGO` |

Consecuencia importante: **una señal necesita F1 y F3 a favor**. Aunque se alcancen 6/7 filtros, si el momentum y las EMAs discrepan, el veredicto es `ESPERAR`.

### 7.2 Confianza

| Filtros | Sesgo direccional | Etiqueta |
|---:|---|---|
| 6–7 | ALCISTA o BAJISTA | `Alto (6-7/7)` |
| 5 | ALCISTA o BAJISTA | `Medio (5/7)` |
| ≤ 4 | ALCISTA o BAJISTA | `Bajo` |
| < 5 | RANGO | `Nulo` |
| ≥ 5 | RANGO | `Bajo (señal mixta)` |

### 7.3 Veredicto

```text
si blackout_macro:
    NO OPERAR
sino si filtros ≥ 5 y sesgo == ALCISTA:
    LONG
sino si filtros ≥ 5 y sesgo == BAJISTA:
    SHORT
sino:
    ESPERAR
```

`NO OPERAR` se usa solo durante el blackout macro. Para las métricas históricas se normaliza a `ESPERAR`, de modo que el precio sigue contando pero no se simula una entrada.

## 8. Plan de trade: entrada, stop y objetivo

La entrada propuesta es el **cierre de la vela 4H** usado en el análisis. El stop es estructural y el objetivo se calcula a **2R**.

### LONG

```text
SL = min(POC, EMA55)          si ambos existen
SL = precio × 0.97            si faltan datos
riesgo = max(precio − SL, precio × 0.01)
TP = precio + 2 × riesgo
TP1 = (precio + TP) / 2
```

### SHORT

```text
SL = max(POC, EMA55)          si ambos existen
SL = precio × 1.03            si faltan datos
riesgo = max(SL − precio, precio × 0.01)
TP = precio − 2 × riesgo
TP1 = (precio + TP) / 2
```

Notas:

- El stop nunca queda a menos del **1 %** del precio; es un mínimo de distancia, no un máximo.
- El stop puede quedar lejos si el POC o la EMA55 están distantes. En la práctica se han visto stops del **5,88 %** al **6,93 %**.
- **TP1 es el punto medio (1R)** y **TP2 es 2R**. RiskGuard valida el R:R contra TP2; TP1 es informativo.
- Si el precio ya superó el stop antes de abrir la demo, la entrada se descarta.

## 9. RiskGuard y dimensionamiento

### 9.1 Parámetros

| Parámetro | Valor actual | Significado real |
|---|---:|---|
| `ACCOUNT_BALANCE` | 20 | Balance de referencia |
| `MAX_RISK_PERCENT` | 50 | **Margen** por operación, no riesgo máximo |
| `LEVERAGE` | 3 | Apalancamiento |
| `MIN_RR_RATIO` | 2.0 | R:R mínimo |
| `MAX_CONCURRENT_SIGNALS` | 2 | Declarado, **no aplicado** por el código |
| `TRADING_PAIRS` | 3 pares | Declarado, **no aplicado**; los pares están fijos en `main.py` |
| `SIGNAL_COOLDOWN_HOURS` | 4 | Declarado, **no aplicado**; el cooldown está fijo en 4 h |

### 9.2 Fórmulas

```text
margen_usd   = balance × 50 %
nocional_usd = margen_usd × 3
cantidad     = nocional_usd / entrada
stop_pct     = |entrada − stop| / entrada × 100
riesgo_usd   = nocional_usd × stop_pct / 100
riesgo_pct   = riesgo_usd / balance × 100
liquidación  ≈ entrada × (1 − 1/3) para LONG
             ≈ entrada × (1 + 1/3) para SHORT
```

El nombre `MAX_RISK_PERCENT` es engañoso: **50 % es el margen**, no el riesgo. El riesgo real depende de la distancia al stop y con 3x es aproximadamente `1,5 × stop_pct`.

### 9.3 Ejemplo con $20

| Stop | Margen | Nocional | Riesgo al stop | % de la cuenta |
|---:|---:|---:|---:|---:|
| 2,00 % | $10,00 | $30,00 | $0,60 | 3,00 % |
| 5,88 % | $10,00 | $30,00 | $1,76 | 8,82 % |
| 6,93 % | $10,00 | $30,00 | $2,08 | 10,40 % |
| 10,00 % | $10,00 | $30,00 | $3,00 | 15,00 % |

### 9.4 Dos posiciones simultáneas

La demo permite hasta **2 posiciones**. Cada una calcula su margen como 50 % del balance, limitado por el margen disponible. Con $20:

- Primera posición: margen $10, nocional $30.
- Segunda posición: margen $10, nocional $30.
- Total: **margen $20 (100 % del balance)**, **nocional $60 (3x el balance)**.
- Si ambas pierden en el stop con stops del 6,93 %: **riesgo combinado ≈ $4,16 (20,8 % de la cuenta)**.

No existe un límite de riesgo combinado ni una correlación entre activos. `MAX_CONCURRENT_SIGNALS=2` no se aplica en el código; el límite real de la demo es `DEMO_MAX_POSITIONS=2`.

### 9.5 Qué bloquea RiskGuard

- Falta entrada o stop.
- Stop igual a la entrada.
- Stop en el lado incorrecto para LONG/SHORT.
- R:R calculado contra TP2 inferior a 2.
- Precios no positivos o niveles incoherentes.

RiskGuard **no** comprueba exposición simultánea, margen disponible, correlación ni liquidez. La demo sí limita el margen disponible y el número de posiciones.

## 10. Calendario macro y blackout

Fuente principal: calendario de EE.UU. de TradingView. Respaldo: ForexFactory (solo USD). Caché de 30 minutos; si falla la red, se usa caché vencida o una lista de eventos conocidos sin fecha.

| Nivel | Ventana antes | Ventana después | Horizonte | Bloquea |
|---|---:|---:|---:|---|
| Crítico | 24 h | 4 h | 30 días | Sí |
| Alto | 6 h | 2 h | 14 días | Sí |
| Medio | 0 | 0 | 7 días | No |

Ejemplos de eventos críticos: NFP, decisión de tipos FED/FOMC, CPI, PCE, PIB y tasa de desempleo. Altos: PPI, ventas minoristas, ADP, JOLTS, confianza del consumidor, bienes duraderos, vivienda e ISM.

Durante un blackout activo:

- El análisis devuelve **`NO OPERAR`** antes de calcular los filtros.
- No se generan señales nuevas ni notificaciones.
- En la demo, una posición abierta se cierra porque cualquier veredicto distinto a su dirección se interpreta como salida. **Esto es un punto a revisar:** un blackout podría solo bloquear entradas nuevas, no forzar el cierre.

## 11. Notificaciones de Telegram

- Solo se envían con `main.py --notify`.
- Se notifican únicamente `LONG` y `SHORT`.
- Cooldown por símbolo: **4 horas** (fijo en `main.py`, no leído de `SIGNAL_COOLDOWN_HOURS`).
- El cooldown solo evita **repetir la notificación**; no impide que el análisis genere la señal ni que la demo abra una posición.
- El mensaje incluye entrada, stop, TP, R:R, margen, nocional, apalancamiento, distancia al stop, riesgo en USD y %, filtros y razones.
- **No hay notificación de cierre** de la demo; el monitor solo escribe en el journal.

## 12. Historial y rendimiento

### 12.1 Registro

- Base SQLite: `data/history.db`.
- Una fila por moneda en cada corrida de `main.py`.
- Fecha y hora reales (`run_ts`, `run_iso`).
- Se guardan precio, veredicto, sesgo, confianza, filtros, ADX, funding, POC, entrada, stop, TP, R:R, riesgo, tamaño, blackout y razones.
- Los pares mock se guardan con `is_mock = 1` y se excluyen por defecto del rendimiento.

### 12.2 Métricas

Para cada moneda se calcula:

- Retorno del mercado (primera → última observación).
- Máxima caída del mercado.
- Retorno del bot con `ESPERAR = fuera`.
- Retorno del bot manteniendo posición en `ESPERAR`.
- Número de trades, acierto, trade medio y profit factor.
- Retorno medio y acierto hacia adelante a **15 min, 1 h y 4 h** para LONG y SHORT.
- Cuenta dimensionada con $20, margen 50 %, 3x y R:R 2.

### 12.3 Modelo de la cuenta histórica

- Cada moneda se evalúa con una **cuenta independiente de $20**; no es una cartera combinada.
- Entra al precio de la observación cuando aparece LONG/SHORT.
- Cierra al cambiar la señal o al final del historial.
- El stop sale de la fila histórica; si falta, se usa 1 %.
- El TP 2R se muestra como referencia y **no se asume alcanzado**.
- No se simulan stops, take profits ni liquidaciones; por eso el resultado histórico no es comparable con la demo.
- No se descuentan comisiones ni funding.

### 12.4 Profit factor

Si no hay pérdidas y sí ganancias, el profit factor es infinito. Para evitar `Infinity` en JSON se publica:

```json
{ "profit_factor_infinite": true, "profit_factor": null }
```

## 13. Demo paper trading

La demo es una **cuenta virtual combinada de $20**. Usa precios reales, pero no envía órdenes ni usa claves API para operar.

### 13.1 Apertura

- Se abre cuando el análisis entrega LONG/SHORT y no hay posición en esa moneda.
- Precio de entrada: **último ticker público** de BingX; si falla, el precio del análisis.
- Stop: el stop estructural del análisis. Si el precio ya lo rebasó, **no abre**.
- TP: se recalcula a **2R desde la entrada real** para no deformar el R:R.
- Margen: `min(50 % del balance, margen disponible)`.
- Nocional: margen × 3.
- Máximo: **2 posiciones**.
- Liquidez: margen aislado; la pérdida máxima simulada por posición es su margen.
- Los pares mock se ignoran.

### 13.2 Cierre

| Condición | Precio de cierre |
|---|---|
| Stop loss | Precio observado (puede haber hueco) |
| Take profit | Nivel de TP |
| Liquidación | Precio de liquidación aproximado |
| Cambio de señal | Precio observado |
| Cualquier otro veredicto (`ESPERAR`, `NO OPERAR`) | Precio observado |

Tras un cierre por stop, TP o liquidación, la misma moneda no reabre durante **60 minutos** (`DEMO_REENTRY_COOLDOWN_MIN`).

### 13.3 Monitor de 1 minuto

- Revisa solo stop, TP y liquidación de posiciones abiertas.
- No abre posiciones ni reanaliza.
- Actualiza el PnL no realizado y el `updated_at` de la cuenta.
- Usa un bloqueo `flock` para no chocar con la corrida de 15 minutos.
- Sin comisiones, funding ni slippage; la liquidación es una aproximación.

### 13.4 Idempotencia

La corrida de 15 minutos procesa cada `run_ts` una sola vez. Si se ejecuta dos veces con el mismo estado, no duplica entradas ni cierres. `--force` permite reprocesar.

## 14. Cadencia y latencias

| Proceso | Frecuencia | Observación |
|---|---|---|
| Análisis y demo | 15 min | La señal usa velas 4H cerradas |
| Monitor de stop/TP | 1 min | Solo posiciones abiertas |
| Publicación del dashboard | 15 min | GitHub Pages puede cachear hasta 10 min |
| Precisión del timer de análisis | ±1 min | Puede retrasar la corrida |
| Precisión del monitor | 20 s | Más margen de puntualidad |

Consecuencias:

- La **entrada** puede llegar hasta ~15 minutos después del cierre 4H, más la precisión del timer y el tiempo de ejecución.
- La **salida** se revisa cada minuto, pero no tick a tick: un mechazo dentro de ese minuto puede no detectarse.
- `Linger=no`: si se cierra la sesión de usuario, los servicios se detienen.
- `Persistent=no`: si el equipo está apagado o suspendido, no se recuperan las corridas perdidas.

## 15. Parámetros vigentes

| Parámetro | Valor | Dónde se usa |
|---|---:|---|
| `ACCOUNT_BALANCE` | 20 | RiskGuard e historial |
| `MAX_RISK_PERCENT` | 50 | Margen por operación |
| `MIN_RR_RATIO` | 2.0 | R:R mínimo |
| `LEVERAGE` | 3 | Nocional |
| `MAX_CONCURRENT_SIGNALS` | 2 | **No aplicado** |
| `TRADING_PAIRS` | 3 pares | **No aplicado**; pares fijos |
| `SIGNAL_COOLDOWN_HOURS` | 4 | **No aplicado**; cooldown fijo |
| `DASHBOARD_PORT` | 8091 | Dashboard local |
| `DEMO_BALANCE` | 20 | Cuenta demo |
| `DEMO_MARGIN_PCT` | 50 | Margen demo |
| `DEMO_LEVERAGE` | 3 | Apalancamiento demo |
| `DEMO_MAX_POSITIONS` | 2 | Máximo de posiciones |
| `DEMO_RR` | 2 | TP demo |
| `DEMO_REENTRY_COOLDOWN_MIN` | 60 | Bloqueo tras stop/TP/liq |
| `MIN_FILTERS_FOR_SIGNAL` | 5 | Umbral de veredicto |
| `COOLDOWN_HOURS` | 4 | Notificaciones Telegram |
| ADX clave | 23 | F2 |
| Pendiente ADX | ±0,1 | F2 |
| Distancia POC | ≤ 1,0 % | F4 |
| Momentum F5 | > 0,15 % con squeeze, o > 0,5 % | F5 |
| Momentum F6 | < 1,0 % con squeeze | F6 |

## 16. Checklist de una señal operable

Para que una señal pase a la demo debe cumplir **todo** esto:

1. Datos 4H reales (no mock) y velas cerradas.
2. Sin blackout macro activo.
3. Al menos **5/7** filtros.
4. F1 y F3 alineados en la misma dirección (sesgo).
5. Stop en el lado correcto y distinto de la entrada.
6. R:R contra TP2 **≥ 2**.
7. RiskGuard sin bloqueo.
8. En la demo: slot libre, margen disponible y sin cooldown de reentrada.

## 17. Hallazgos y puntos a revisar

Esta sección es la más útil para analizar el sistema. No son cambios aplicados; son observaciones sobre el comportamiento actual.

### 17.1 El 1H no participa en la decisión

El sistema descarga y muestra 1H, pero el veredicto se decide solo con 4H, 1D y BTC. La etiqueta “1H confirmación” es aspiracional: **hoy no confirma nada**. Si se quiere usar como confirmación, hay que definir una regla explícita y aplicarla.

### 17.2 `MAX_RISK_PERCENT` no es el riesgo

Vale 50, pero se usa como **margen**. El riesgo real al stop es `1,5 × stop_pct` con 3x. Un stop del 6,93 % implica ~10,4 % de la cuenta por posición, no 50 %. El nombre induce a error y conviene separar “margen” de “riesgo máximo”.

### 17.3 Dos posiciones pueden consumir el 100 % del margen

Cada posición usa 50 % del balance; con dos, el margen total llega al 100 % y el nocional al 300 % del balance. No hay un tope de riesgo combinado. Con stops del 6,93 %, dos pérdidas simultáneas cuestan ~20,8 % de la cuenta. `MAX_CONCURRENT_SIGNALS` no se aplica.

### 17.4 El blackout cierra posiciones en la demo

Durante un blackout, el veredicto es `NO OPERAR`; la demo trata cualquier veredicto distinto a la dirección abierta como salida. Esto puede cerrar una posición por un evento macro, no por precio. Es una decisión de riesgo defendible, pero debe ser explícita: ¿el blackout bloquea entradas nuevas o también fuerza salidas?

### 17.5 Historial y demo no son comparables

- Historial: una cuenta de $20 **por moneda**, sin stops/TP, cierre al cambiar la señal.
- Demo: una cuenta de $20 **combinada**, con stop, TP, liquidación y monitor.

Los resultados de la tabla de rendimiento no deben leerse como el resultado esperado de la demo.

### 17.6 F6 y la doble contabilidad del momentum

F1, F5 y F6 usan el mismo Squeeze. F6 puede pasar con cualquier `bias` no neutral, incluso si el squeeze se resolvió en contra de la tendencia. Esto hace que 5/7 sea más fácil de alcanzar de lo que sugiere el número, y puede sobreponderar el momentum frente a estructura o volumen.

### 17.7 F2 acepta ADX descendente

`ADX > 23` con pendiente descendente cuenta como fuerza confirmada. En lectura clásica, un ADX alto pero cayendo puede ser agotamiento. Conviene decidir si F2 debe exigir pendiente ascendente o si la descendente es válida para la estrategia.

### 17.8 F7 es “no conflicto”, no alineación triple

Si el 1D está en `rango`, F7 puede pasar con tal de que BTC no vaya en contra de la 4H. La etiqueta del mensaje dice “alineado con 1D”, pero la condición real es más laxa.

### 17.9 Funding y Open Interest no se usan

Se descargan y se muestran, pero no entran en ningún filtro ni en el sizing. Si se quieren usar como veto o confirmación, hay que definir la regla y documentarla.

### 17.10 Configuración declarada que no se aplica

- `MAX_CONCURRENT_SIGNALS=2`: no se lee.
- `TRADING_PAIRS`: no se lee; los pares están fijos.
- `SIGNAL_COOLDOWN_HOURS=4`: no se lee; el cooldown está fijo.
- `signal_state.json`: se escribe en un caso limitado y no se usa para decidir.
- `.env.example`: sigue mostrando `ACCOUNT_BALANCE=10000` y `MAX_RISK_PERCENT=1.0`, que no reflejan la configuración actual.

### 17.11 Latencias y disponibilidad

- Entrada: hasta ~15 min después del cierre 4H, más precisión del timer.
- Salida: hasta ~1 min, sin vigilancia tick a tick.
- `Linger=no`: los servicios mueren al cerrar sesión.
- Sin equipo encendido 24/7 o VPS, hay huecos.
- GitHub Pages puede mostrar datos hasta 10 min atrasados; el dashboard local va al día.

### 17.12 Costes y supuestos optimistas

La demo y el historial no descuentan comisiones, funding ni slippage. La liquidación es una aproximación de margen aislado (`1/apalancamiento`) e ignora margen de mantenimiento y tarifas. En real, el resultado sería peor.

### 17.13 Fallback a mock

Si la API falla o falta una vela, el análisis puede devolver mock. La demo lo ignora y el historial lo excluye, pero el dashboard puede mostrar un veredicto con datos mock. Hay que revisar siempre la fuente (`BingX` vs `MOCK`).

### 17.14 Notificaciones sin cierres

Telegram avisa de entradas nuevas, pero no de cierres de la demo. Para operar con disciplina, conviene un aviso de cierre o un resumen periódico.

### 17.15 Seguridad

El documento no contiene claves. La clave de BingX que se compartió en el chat debe rotarse y configurarse con permiso de **solo lectura**, sin retiro y con IP whitelist. El código no tiene funciones de órdenes, pero la clave sigue siendo un secreto.

## 18. Ejemplo numérico completo

Supongamos un SHORT con entrada $100, stop $106 y TP $88, con cuenta de $20, margen 50 %, 3x y R:R 2.

| Concepto | Cálculo | Resultado |
|---|---|---:|
| Margen | $20 × 50 % | $10,00 |
| Nocional | $10 × 3 | $30,00 |
| Cantidad | $30 / $100 | 0,30 |
| Distancia al stop | ($106 − $100) / $100 | 6,00 % |
| Riesgo al stop | $30 × 6 % | $1,80 |
| Riesgo sobre cuenta | $1,80 / $20 | 9,00 % |
| TP 2R | $100 − 2 × $6 | $88,00 |
| Ganancia en TP | 2 × $1,80 | +$3,60 |
| Retorno en TP | $3,60 / $20 | +18,00 % |
| Liquidación SHORT | $100 × (1 + 1/3) | $133,33 |

Si se abren dos posiciones con el mismo riesgo, el riesgo combinado es **$3,60 (18 %)**; con stops del 6,93 %, **$4,16 (20,8 %)**.

## 19. Glosario

| Término | Definición |
|---|---|
| **4H gatillo** | Marco que genera la señal principal |
| **1D contexto** | Marco mayor usado solo en F7 |
| **Squeeze** | Compresión de volatilidad Bollinger dentro de Keltner |
| **POC** | Precio con mayor volumen acumulado en el perfil |
| **ADX** | Fuerza de tendencia; no indica dirección |
| **Sesgo** | Dirección que exige coincidencia de momentum y EMAs |
| **R** | Distancia de entrada a stop; 2R es el doble |
| **Margen** | Capital bloqueado como garantía; no es la pérdida máxima en un gap |
| **Nocional** | Tamaño de la posición: margen × apalancamiento |
| **Profit factor** | Ganancias brutas / pérdidas brutas |
| **MDD** | Máxima caída desde un máximo de equity |
| **Paper trading** | Simulación con precios reales, sin órdenes reales |
| **Blackout** | Ventana alrededor de un evento macro en la que no se opera |

## 20. Archivos de referencia

| Archivo | Contenido |
|---|---|
| `main.py` | Análisis, 7 filtros, veredicto, persistencia |
| `data_fetcher.py` | Velas, EMA, Squeeze, ADX, VPVR, contexto BTC |
| `risk_guard.py` | Validación, margen, nocional, riesgo y R:R |
| `calendar_fetcher.py` | Calendario macro y ventanas de blackout |
| `notifier.py` | Mensajes de Telegram y cooldown |
| `history_store.py` | Esquema y registro SQLite |
| `history_report.py` | Métricas de rendimiento por moneda |
| `demo_trader.py` | Cuenta demo, monitor de 1 min y bloqueo |
| `dashboard_server.py` | Dashboard local y API de estado |
| `publish_site.py` | Publicación en GitHub Pages |
| `AGENTS.md` | Reglas del proyecto: solo lectura, sin órdenes |

## 21. Conclusión

La implementación es coherente con la estructura de Trading Latino: 4H como gatillo, 1D como contexto, 7 filtros, sesgo por momentum + EMAs y gestión de riesgo determinista. La demo permite observar el comportamiento sin riesgo real y el monitor de 1 minuto reduce el problema de las salidas lentas.

Los puntos que más pueden distorsionar el análisis son:

1. **El 1H no se usa**, aunque se presente como confirmación.
2. **El 50 % es margen, no riesgo**; el riesgo real por operación es menor, pero dos posiciones pueden sumar ~20 % de la cuenta.
3. **No hay tope de riesgo combinado** y `MAX_CONCURRENT_SIGNALS` no se aplica.
4. **El blackout cierra posiciones en la demo**, no solo bloquea entradas.
5. **Historial y demo usan modelos de cuenta distintos**, así que no son comparables.
6. **F1/F5/F6 están correlacionados**, lo que facilita alcanzar 5/7.
7. **Faltan costes reales**: comisiones, funding y slippage.

> **Recordatorio:** este documento describe una simulación. Para operar en real habría que cambiar el alcance del proyecto, añadir ejecución y gestión de órdenes, y validar el sistema con datos fuera de muestra. No es asesoramiento financiero. Rota la clave de BingX expuesta y usa solo permisos de lectura.
