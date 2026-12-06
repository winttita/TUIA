# Guía de Estudio: TP2 de clasificación, código explicado (ítems 1 a 7)

## Objetivo de Aprendizaje

Explicar cada decisión del notebook `TP2/TP-clasificacion-AA1.ipynb` y qué hace cada línea de código, en especial la diferencia entre `fit`, `transform` y `fit_transform`, para responder en la defensa del trabajo práctico. Cubre los ítems 1 a 7, según el estado del repositorio al 22/11/2026 (último cambio de TP2: commit `3cdb41c`). Este archivo es solo para estudiar: no se copia al notebook ni al repositorio, porque el enunciado desaprueba los comentarios generados por IA.

## Conceptos Clave

- **Clasificación binaria**: predecir una de dos clases. Acá, si mañana llueve (`RainTomorrow` = Yes) o no. La clase positiva es "llueve".
- **Probabilidad y umbral**: el modelo da una probabilidad de lluvia y una regla la convierte en decisión: si es mayor o igual al umbral, predice lluvia. El umbral por defecto es 0,5, pero se puede elegir otro.
- **Regresión logística**: calcula una combinación lineal de las variables (z) y la pasa por la **sigmoide**, p = 1 / (1 + e^(−z)), para obtener una probabilidad entre 0 y 1. Se entrena minimizando la **entropía cruzada binaria**.
- **Desbalance de clases** e **Imbalance Ratio (IR)**: cuántos días secos hay por cada día con lluvia. En train es 3,43 (22,5 % de días con lluvia). Con desbalance, el accuracy engaña.
- **`class_weight="balanced"`**: pondera cada error según la frecuencia de su clase, así que los errores en días de lluvia pesan más.
- **Fuga de datos (data leakage)**: usar información que no estaría disponible al momento de predecir. En el TP aparece con la columna `RainfallTomorrow` y al calcular estadísticas con validación o test.
- **Train, validación y test**: train ajusta el modelo, validación sirve para decidir (umbral, método de imputación, hiperparámetros) y test se usa al final, solo para informar. Acá se cortan por fecha: 70 %, 15 % y 15 %.
- **`fit`, `transform` y `fit_transform`**: `fit` aprende parámetros de los datos, `transform` los aplica y `fit_transform` hace las dos cosas juntas. Todo lo que se aprende sale solo de train.
- **Estandarización**: restar la media y dividir por el desvío (`StandardScaler`) para que las variables queden en escalas comparables.
- **Imputación**: completar nulos. Acá, mediana por ciudad y mes (con respaldo por ciudad y global) en las numéricas y moda por ciudad en las categóricas, calculadas solo con train.
- **ARIMA**: modelo de series de tiempo que predice un valor a partir de los anteriores. Se probó para imputar y no mejoró el modelo.
- **Codificación seno y coseno**: representa variables circulares (mes, dirección del viento) con dos columnas, para que diciembre quede cerca de enero y N cerca de NNW.
- **Matriz de confusión**: cuenta **VP** (lluvia detectada), **VN** (seco acertado), **FP** (falsa alarma) y **FN** (lluvia que se escapó).
- **Métricas**: accuracy = aciertos / total; **precisión** = VP / (VP + FP); **recall** = VP / (VP + FN); **especificidad** = VN / (VN + FP); **F1** = media armónica de precisión y recall.
- **Curva ROC y AUC**: la ROC grafica el recall contra la tasa de falsos positivos para todos los umbrales. El AUC es el área bajo la curva: 1 es perfecto y 0,5 es azar. No depende del umbral.
- **Umbral más cercano a (0, 1)**: el punto de la curva ROC de validación que minimiza la distancia al punto ideal (sin falsos positivos ni negativos).
- **Sobreajuste y subajuste**: sobreajuste es rendir mucho mejor en train que en test; subajuste es rendir mal en ambos porque el modelo es demasiado simple.
- **Modelo base**: una regla simple sin entrenamiento que sirve de piso. Acá, "mañana llueve si hoy llovió".
- **Hiperparámetros**: valores que se fijan antes de entrenar (`C`, `l1_ratio`, `class_weight`; capas, neuronas, dropout, `learning_rate`). Los coeficientes, en cambio, son parámetros: salen del entrenamiento.
- **k-folds, grid search y Optuna**: k-folds parte los datos en k partes al azar; grid search prueba todas las combinaciones de una grilla; Optuna elige cada prueba según las anteriores.
- **SHAP**: reparte la diferencia entre la predicción de un día y la predicción promedio entre las variables. El **valor base** es esa predicción promedio. Una explicación **local** es de un día y una **global** resume todos.
- **AutoML (PyCaret)**: entrena y compara muchos modelos de forma automática y devuelve el mejor.
- **Red neuronal**: capas de neuronas que combinan sus entradas y aplican una **activación** (ReLU en las ocultas, sigmoide en la salida). **Dropout** apaga neuronas al azar para regularizar, **Adam** actualiza los pesos, una **época** es una pasada completa por train y un **lote** es el grupo de días de cada actualización.

## Desarrollo Estructurado

### Mapa del notebook

| Sección | Celdas |
|---|---|
| Ítem 1: análisis descriptivo y preparación de los datos | 2 a 3 |
| Descripción del dataset | 4 a 4 |
| Tipos de variables | 5 a 9 |
| Datos faltantes | 10 a 22 |
| Fuga de datos: `RainfallTomorrow` | 23 a 25 |
| División en train, validación y test | 26 a 29 |
| Visualización de los datos | 30 a 40 |
| ¿Está balanceado el dataset? | 41 a 44 |
| Matriz de correlación | 45 a 49 |
| Escalado | 50 a 54 |
| Imputación de los nulos que quedan | 55 a 74 |
| Codificación de las variables categóricas | 75 a 81 |
| Ítem 2: regresión logística | 82 a 99 |
| Ítem 3: modelo base | 100 a 103 |
| Ítem 4: optimización de hiperparámetros | 104 a 120 |
| Ítem 5: explicabilidad con SHAP | 121 a 137 |
| Ítem 6: AutoML con PyCaret | 138 a 145 |
| Ítem 7: redes neuronales | 146 a 175 |

### Cómo se conectan los pasos

1. Cargar el dataset y trabajar sobre una copia (`df_clima`).
2. Eliminar las columnas con 30 % o más de nulos, las filas con 50 % o más de nulos y las filas sin `RainTomorrow`.
3. Eliminar `RainfallTomorrow`, que contiene la respuesta.
4. Dividir por fecha en train, validación y test, antes de calcular cualquier estadístico.
5. Visualizar, medir el balance de clases y la correlación, solo con train.
6. Escalar: `fit_transform` en train y `transform` en validación y test.
7. Imputar los nulos con la mediana por ciudad y mes, calculada con train. Comparar con un ARIMA.
8. Codificar las categóricas y armar la matriz de 23 columnas.
9. Entrenar la regresión logística (sin balancear y balanceada), medirla y elegir el umbral en validación.
10. Comparar con el modelo base.
11. Optimizar hiperparámetros (grid search y Optuna), explicar con SHAP, comparar con AutoML y con una red neuronal.

### fit, transform y fit_transform

Muchos objetos de scikit-learn primero aprenden algo de los datos y después lo aplican. Estos tres métodos separan esos dos pasos.

| Método | Qué hace | Sobre qué datos |
|---|---|---|
| `fit(X)` | Aprende los parámetros (media y desvío, coeficientes). No devuelve datos transformados. | Solo train |
| `transform(X)` | Aplica lo aprendido, sin recalcular. | Train, validación y test |
| `fit_transform(X)` | Hace `fit` y `transform` juntos sobre los mismos datos. | Solo train |

Con un `StandardScaler` y números chicos se ve la diferencia. El 50 de test es un valor que train nunca vio, y tiene que verse como extraño:

```text
train = [10.0, 12.0, 11.0, 13.0, 12.0]   test = [14.0, 50.0]
fit(train)               -> media = 11.60, desvío = 1.020
transform(train)         -> [-1.57, 0.39, -0.59, 1.37, 0.39]
transform(test)          -> [2.35, 37.65]   (correcto)
fit_transform(test)      -> [-1.0, 1.0]   (incorrecto: media = 32, desvío = 18)
```

Con los parámetros de train (media 11,6, desvío 1,02), el 50 da 37,65 desvíos: se nota que es un dato raro. Si se hace `fit_transform` sobre test, el escalador aprende media 32 y desvío 18 de los datos de test y el 50 pasa a valer 1: el escalado usó información que el modelo no debería conocer. Eso es fuga de datos.

En el notebook:

- `fit_transform` en las celdas 51; `transform` en 51, 61.
- Los modelos siguen la misma lógica: `fit` solo con train (celdas 60, 62, 65, 69, 83, 109, 114, 118, 139, 149, 157, 160) y después `predict_proba` o `predict` sobre cualquier conjunto, con el mismo modelo ya entrenado.
- Las medianas y modas de la imputación y los parámetros del ARIMA también se calculan solo con train y se aplican igual a validación y test.

### Código explicado

Cada bloque es el código del notebook sin cambios, seguido de qué hace y por qué, y de la salida que tiene guardada.

**Celda 0**

```python
# Librerías y configuración de gráficos y tablas
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

Importa las librerías base: `pandas` para las tablas, `numpy` para el cálculo numérico, `matplotlib` y `seaborn` para los gráficos. Las de `scikit-learn`, `statsmodels`, `cartopy`, `optuna` y `shap` se importan en la celda donde se usan.

**Celda 1**

```python
# Carga del dataset
df_weather = pd.read_csv("./Data/weatherAUS_2026C2.csv", index_col=0)
```

Lee el CSV y lo guarda en `df_weather`.



- `index_col=0` usa la primera columna del archivo (un índice guardado) como índice de la tabla. Sin eso aparecería una columna extra llamada `Unnamed: 0`.
- La ruta `./Data/...` es relativa: el notebook tiene que ejecutarse desde la carpeta `TP2`.


#### Ítem 1: análisis descriptivo y preparación de los datos

**Celda 3**

```python
# Copia del dataset tal como se cargó, con la fecha como datetime
df_clima = df_weather.copy()
df_clima['Date'] = pd.to_datetime(df_clima['Date'])
df_clima.shape
```

Crea la copia de trabajo `df_clima` y deja el original intacto.



- `.copy()` duplica la tabla. Sin eso, los cambios sobre `df_clima` también modificarían `df_weather`.
- `pd.to_datetime` convierte la fecha de texto a tipo fecha. Hace falta para ordenar, cortar por fecha y sacar el mes.
- `.shape` devuelve (filas, columnas): 145.412 filas y 24 columnas.

Salida guardada:

```text
(145412, 24)
```


##### Descripción del dataset

Una fila por día y por ciudad: 145.412 filas, 49 ciudades y 24 columnas, entre el 1/11/2007 y el 24/6/2017. `RainTomorrow` es el target y vale Yes si `RainfallTomorrow` supera 1 mm.


##### Tipos de variables

Numéricas continuas (temperaturas, lluvia, viento, humedad, presión), nubosidad en octas (discreta), categóricas (ciudad, tres direcciones de viento y `RainToday`), la fecha y el target.

**Celda 6**

```python
# Estadísticas de las variables numéricas: rango, media, mediana y dispersión
df_clima.describe().T
```

Resumen estadístico de las variables numéricas y de la fecha: cantidad de valores no nulos (`count`), media, desvío, mínimo, cuartiles y máximo.

`.T` transpone la tabla para tener una fila por variable. Sirve para ver rango y dispersión, que es lo que pide el enunciado.

Salida guardada:

```text
                     count                        mean                  min  \
Date                145412  2013-04-04 08:55:50.149919  2007-11-01 00:00:00
MinTemp           143928.0                   12.196528                 -9.7
MaxTemp           144159.0                   23.223064                 -5.1
Rainfall          142152.0                    2.361516                  0.0
Evaporation        82658.0                    5.468616                  0.0
Sunshine           75616.0                    7.611241                  0.0
WindGustSpeed     135159.0                   40.036668                  6.0
WindSpeed9am      143645.0                   14.067277                  0.0
WindSpeed3pm      142351.0                   18.661899                  0.0
Humidity9am       142759.0                   68.861521                  0.0
Humidity3pm       140907.0                   51.532206                  0.0
Pressure9am       130351.0                 1017.647237                980.3
Pressure3pm       130388.0                  1015.25508                977.4
Cloud9am           89542.0                    4.447287                  0.0
Cloud3pm           86076.0                     4.50977                  0.0
Temp9am           143646.0                   16.991981                 -8.0
Temp3pm           141805.0                    21.68336                 -5.8
RainfallTomorrow  142153.0                    2.361242                  0.0
                                  25%                  50%  \
Date              2011-01-10 00:00:00  2013-06-02 00:00:00
MinTemp                           7.6                 12.0
MaxTemp                          17.9                 22.6
Rainfall                          0.0                  0.0
Evaporation                       2.6                  4.8
Sunshine                          4.8                  8.4
WindGustSpeed                    31.0                 38.0
WindSpeed9am                      7.0                 13.0
...
```

**Celda 7**

```python
# Variables categóricas: cantidad de valores distintos y el más frecuente
df_clima.select_dtypes(include='str').describe().T
```

Lo mismo para las columnas de texto: cuántos valores distintos hay (`unique`), cuál es el más frecuente (`top`) y cuántas veces aparece (`freq`).

Según la versión de pandas, `include='str'` puede dar error y hay que escribir `include='object'`.

Salida guardada:

```text
               count unique       top    freq
Location      145412     49  Canberra    3435
WindGustDir   135096     16         W    9910
WindDir9am    134850     16         N   11754
WindDir3pm    141186     16        SE   10837
RainToday     142152      2        No  110276
RainTomorrow  142153      2        No  110281
```

**Celda 8**

```python
# Rango de fechas y cantidad de ciudades
print('Desde', df_clima['Date'].min().date(), 'hasta', df_clima['Date'].max().date())
print('Ciudades:', df_clima['Location'].nunique())
```

Imprime la primera y la última fecha y la cantidad de ciudades. `.min()` y `.max()` dan los extremos; `.date()` muestra solo la fecha sin la hora; `.nunique()` cuenta valores distintos.

Salida guardada:

```text
Desde 2007-11-01 hasta 2017-06-24
Ciudades: 49
```


###### Qué muestran las estadísticas


##### Datos faltantes

Sunshine, Evaporation, Cloud3pm y Cloud9am tienen entre 38 % y 48 % de nulos y se eliminan (corte en 30 %). Después se eliminan las filas con 50 % o más de nulos en las columnas que quedan (1.275) y las que no tienen `RainTomorrow` (2.314): el target no se imputa. En total se pierden 3.589 filas, el 2,47 %.

**Celda 11**

```python
# Porcentaje de nulos por columna sobre el dataset original
pct_nulos_original = (df_clima.isnull().mean() * 100).sort_values(ascending=False)
pct_nulos_original.round(2)
```

Calcula el porcentaje de nulos de cada columna sobre el dataset original.



- `isnull()` devuelve una tabla de True/False.
- `.mean()` sobre booleanos da la proporción de True (True vale 1), o sea la fracción de nulos por columna.
- `* 100` la pasa a porcentaje, `sort_values(ascending=False)` ordena de mayor a menor y `.round(2)` deja dos decimales.

Salida guardada:

```text
Sunshine            48.00
Evaporation         43.16
Cloud3pm            40.81
Cloud9am            38.42
Pressure9am         10.36
Pressure3pm         10.33
WindDir9am           7.26
WindGustDir          7.09
WindGustSpeed        7.05
Humidity3pm          3.10
WindDir3pm           2.91
Temp3pm              2.48
RainToday            2.24
Rainfall             2.24
RainfallTomorrow     2.24
RainTomorrow         2.24
WindSpeed3pm         2.11
Humidity9am          1.82
WindSpeed9am         1.22
Temp9am              1.21
MinTemp              1.02
MaxTemp              0.86
Location             0.00
Date                 0.00
dtype: float64
```

**Celda 12**

```python
# Gráfico del porcentaje de nulos, con la línea del 30 % que usamos de corte
plt.figure(figsize=(12, 5))
pct_nulos_original.plot(kind='bar', color='tab:blue')
plt.axhline(30, color='tab:red', linestyle='--', label='Corte del 30 %')
plt.xlabel('Columna')
plt.ylabel('Valores nulos (%)')
plt.title('Porcentaje de nulos por columna (dataset original)')
plt.legend()
plt.subplots_adjust(bottom=0.3)
plt.figtext(0.5, 0.01, 'Figura 1. Porcentaje de valores nulos por columna sobre el dataset original.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Gráfico de barras (Figura 1) con el porcentaje de nulos por columna y una línea roja en 30 %, que es el corte de decisión.



- `plot(kind='bar')` dibuja las barras; `axhline(30, ...)` traza la línea horizontal.
- `subplots_adjust(bottom=0.3)` deja espacio abajo para las etiquetas del eje y el pie.
- `figtext(...)` escribe el pie de figura en coordenadas relativas a la imagen.

**Celda 13**

```python
# Cantidad de ciudades que no registran nunca cada variable con muchos nulos
cols_muchos_nulos = ['Sunshine', 'Evaporation', 'Cloud3pm', 'Cloud9am', 'Pressure9am', 'WindGustSpeed']
df_clima[cols_muchos_nulos].isnull().groupby(df_clima['Location']).all().sum()
```

Cuenta, para cada variable con muchos nulos, en cuántas ciudades la variable falta **todos** los días.

`isnull().groupby(df['Location']).all()` agrupa por ciudad y pregunta si todos los valores de la columna son nulos; `.sum()` cuenta cuántas ciudades dan True. Muestra que muchos nulos son estaciones que nunca miden esa variable.

Salida guardada:

```text
Sunshine         19
Evaporation      16
Cloud3pm         12
Cloud9am         12
Pressure9am       4
WindGustSpeed     2
dtype: int64
```

**Celda 15**

```python
# Sacamos las columnas con 30 % o más de nulos (calculado sobre el original)
cols_a_eliminar = pct_nulos_original[pct_nulos_original >= 30].index.tolist()
df_clima = df_clima.drop(columns=cols_a_eliminar)
print('Columnas eliminadas:', cols_a_eliminar)
print('Quedan', df_clima.shape[1], 'columnas')
```

Elimina las columnas con 30 % o más de nulos.

`pct_nulos_original[pct_nulos_original >= 30]` filtra la serie con una condición, `.index.tolist()` se queda con los nombres de las columnas y `drop(columns=...)` las saca.

Se usa el porcentaje del dataset **original** (celda 11), no el que quedaría después de otras eliminaciones.

Salida guardada:

```text
Columnas eliminadas: ['Sunshine', 'Evaporation', 'Cloud3pm', 'Cloud9am']
Quedan 20 columnas
```

**Celda 17**

```python
# Cantidad de filas según cuántos nulos tienen, sobre las columnas que quedaron
df_clima.isnull().sum(axis=1).value_counts().sort_index()
```

Cuenta cuántos nulos tiene cada fila, sobre las columnas que quedaron.

`isnull().sum(axis=1)` suma a lo largo de las columnas (`axis=1`), es decir, una cuenta por fila. `value_counts().sort_index()` dice cuántas filas tienen 0 nulos, 1, 2, etc. Sirve para elegir el corte de filas.

Salida guardada:

```text
0     112896
1       6878
2      16093
3       1352
4       2750
5       1126
6       1309
7        260
8       1041
9        432
10       137
11        65
12       556
13       146
14        69
15        21
16        24
17        10
18       247
Name: count, dtype: int64
```

**Celda 18**

```python
# Sacamos las filas con 50 % o más de nulos (10 o más de las 20 columnas)
filas_antes = len(df_clima)
df_clima = df_clima[df_clima.isnull().mean(axis=1) < 0.5]
print('Filas eliminadas:', filas_antes - len(df_clima))
```

Elimina las filas con 50 % o más de nulos.

`isnull().mean(axis=1)` da la fracción de nulos de cada fila; `< 0.5` arma una máscara de True/False y `df[mascara]` se queda con las filas que cumplen. Guarda la cantidad antes para informar cuántas se fueron.

Salida guardada:

```text
Filas eliminadas: 1275
```

**Celda 20**

```python
# Sacamos las filas sin RainTomorrow
filas_antes = len(df_clima)
df_clima = df_clima.dropna(subset=['RainTomorrow'])
print('Filas eliminadas:', filas_antes - len(df_clima))
print(f'Total eliminado: {len(df_weather) - len(df_clima)} filas '
      f'({(len(df_weather) - len(df_clima)) / len(df_weather) * 100:.2f} % del original)')
```

Elimina las filas sin `RainTomorrow`. El target no se imputa porque sería inventar la respuesta que el modelo debe aprender.

`dropna(subset=[...])` mira solo esa columna. Los `print` con `f'...'` insertan los valores calculados dentro del texto; `:.2f` fija dos decimales.

Salida guardada:

```text
Filas eliminadas: 2314
Total eliminado: 3589 filas (2.47 % del original)
```

**Celda 21**

```python
# Efecto sobre la serie de cada ciudad: huecos entre días consecutivos y ciudades que más pierden
original = df_weather.assign(Date=pd.to_datetime(df_weather['Date'])).sort_values('Date')
huecos_antes = (original.groupby('Location')['Date'].diff().dt.days > 1).sum()
huecos_despues = (df_clima.sort_values('Date').groupby('Location')['Date'].diff().dt.days > 1).sum()
print('Huecos de uno o más días dentro de cada ciudad:', huecos_antes, '->', huecos_despues)

perdida_ciudad = 1 - df_clima['Location'].value_counts() / df_weather['Location'].value_counts()
(perdida_ciudad * 100).sort_values(ascending=False).head(5).round(2)
```

Mide el efecto de borrar filas sobre la serie de cada ciudad.



- `original` es el dataset sin tocar, con la fecha como tipo fecha y ordenado por fecha.
- `groupby('Location')['Date'].diff()` calcula, dentro de cada ciudad, la diferencia entre fechas consecutivas; `.dt.days > 1` marca los saltos de más de un día (huecos) y `.sum()` los cuenta.
- `perdida_ciudad` es la fracción de filas que perdió cada ciudad: `1 - filas_actuales / filas_originales`. Se muestran las 5 que más pierden.

Salida guardada:

```text
Huecos de uno o más días dentro de cada ciudad: 143 -> 1672
Location
Melbourne      23.78
Williamtown    15.19
Newcastle       8.92
PearceRAAF      8.48
MountGinini     6.28
Name: count, dtype: float64
```


##### Fuga de datos: `RainfallTomorrow`

`RainTomorrow` es exactamente `RainfallTomorrow > 1`. Esa columna contiene la respuesta y a las 23:59 no se conoce, así que se elimina. Quedan 141.823 filas y 19 columnas.

**Celda 24**

```python
# RainTomorrow es exactamente RainfallTomorrow > 1 mm
(df_clima['RainTomorrow'] == 'Yes').equals(df_clima['RainfallTomorrow'] > 1)
```

Comprueba que `RainTomorrow` es exactamente `RainfallTomorrow > 1`. Compara las dos series con `.equals(...)` y da `True`, o sea que una contiene a la otra.

Salida guardada:

```text
True
```

**Celda 25**

```python
# Sacamos RainfallTomorrow: es información del día siguiente
df_clima = df_clima.drop(columns='RainfallTomorrow')
df_clima.shape
```

Elimina `RainfallTomorrow` porque es información del día siguiente, que a las 23:59 no se conoce. Quedan 141.823 filas y 19 columnas.

Salida guardada:

```text
(141823, 19)
```


##### División en train, validación y test

Corte por fecha: train 99.293 filas (hasta el 11/1/2015), validación 21.298 (hasta el 7/4/2016) y test 21.232 (hasta el 24/6/2017). Con un corte al azar el modelo aprendería de días posteriores, y como el `RainToday` de un día es el `RainTomorrow` del anterior, train tendría la respuesta de días de test.

**Celda 27**

```python
# Cortes por fecha: el primer 70 % de los días es train, el 15 % siguiente validación y el último 15 % test
corte_train = df_clima['Date'].quantile(0.70)
corte_val = df_clima['Date'].quantile(0.85)

train = df_clima[df_clima['Date'] <= corte_train].copy()
val = df_clima[(df_clima['Date'] > corte_train) & (df_clima['Date'] <= corte_val)].copy()
test = df_clima[df_clima['Date'] > corte_val].copy()

for nombre, conjunto in [('Train', train), ('Validación', val), ('Test', test)]:
    print(f"{nombre:<11} {len(conjunto):>6} filas  {conjunto['Date'].min().date()} a {conjunto['Date'].max().date()}  "
          f"{conjunto['Location'].nunique()} ciudades  {(conjunto['RainTomorrow'] == 'Yes').mean() * 100:.1f} % de días con lluvia")
```

Divide los datos por fecha en train (70 %), validación (15 %) y test (15 %).



- `quantile(0.70)` devuelve la fecha por debajo de la cual está el 70 % de las filas. Con ella se arman máscaras: train hasta esa fecha, validación entre las dos fechas y test después.
- `.copy()` evita advertencias de pandas al modificar los subconjuntos más adelante.
- El `for` imprime, por conjunto, filas, rango de fechas, ciudades y porcentaje de días con lluvia. `:<11` alinea el texto a la izquierda y `:>6` a la derecha.

Salida guardada:

```text
Train        99293 filas  2007-11-01 a 2015-01-11  49 ciudades  22.5 % de días con lluvia
Validación   21298 filas  2015-01-12 a 2016-04-07  48 ciudades  20.5 % de días con lluvia
Test         21232 filas  2016-04-08 a 2017-06-24  49 ciudades  23.7 % de días con lluvia
```

**Celda 28**

```python
# Ciudad que falta en validación
set(train['Location']) - set(val['Location'])
```

Diferencia de conjuntos: qué ciudades están en train pero no en validación. Da `Melbourne`, que en ese período no tiene datos.

Salida guardada:

```text
{'Melbourne'}
```


##### Visualización de los datos

Histogramas, boxplots por clase y scatterplots, todos con train. `Rainfall` es muy asimétrica: casi todo ceros con una cola larga (asimetría 9,97).

**Celda 31**

```python
# Variables numéricas continuas
columnas_numericas = train.select_dtypes(include='number').columns.tolist()
columnas_numericas
```

Lista las columnas numéricas de train. `select_dtypes(include='number')` filtra por tipo de dato. Son 12, sin `Date` ni las categóricas.

Salida guardada:

```text
['MinTemp',
 'MaxTemp',
 'Rainfall',
 'WindGustSpeed',
 'WindSpeed9am',
 'WindSpeed3pm',
 'Humidity9am',
 'Humidity3pm',
 'Pressure9am',
 'Pressure3pm',
 'Temp9am',
 'Temp3pm']
```

**Celda 32**

```python
# Histogramas de las continuas en train, con media y mediana
unidades = {'MinTemp': '°C', 'MaxTemp': '°C', 'Temp9am': '°C', 'Temp3pm': '°C', 'Rainfall': 'mm',
            'WindGustSpeed': 'km/h', 'WindSpeed9am': 'km/h', 'WindSpeed3pm': 'km/h',
            'Humidity9am': '%', 'Humidity3pm': '%', 'Pressure9am': 'hPa', 'Pressure3pm': 'hPa'}
fig, axes = plt.subplots(3, 4, figsize=(16, 11))
axes = axes.flatten()

for i, col in enumerate(columnas_numericas):
    ax = axes[i]
    sns.histplot(train[col], bins=40, ax=ax, color='tab:blue', edgecolor='white', alpha=0.7)
    ax.axvline(train[col].mean(), color='tab:red', linestyle='--', linewidth=1.5,
               label=f'Media: {train[col].mean():.2f}')
    ax.axvline(train[col].median(), color='tab:green', linewidth=1.5,
               label=f'Mediana: {train[col].median():.2f}')
    ax.set_title(f'Distribución de {col}', fontweight='bold')
    ax.set_xlabel(f'{col} ({unidades[col]})')
    ax.set_ylabel('Cantidad de días')
    ax.legend(fontsize=8)

plt.suptitle('Distribuciones de las variables numéricas (train)', fontsize=16, fontweight='bold', y=1.01)
plt.tight_layout()
plt.subplots_adjust(bottom=0.08)
plt.figtext(0.5, 0.005, 'Figura 2. Histogramas de las variables numéricas en train, con media y mediana.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Histogramas (Figura 2) de las 12 variables numéricas, con la media (línea roja punteada) y la mediana (línea verde).

`plt.subplots(3, 4)` crea una grilla de 3 por 4 ejes; `flatten()` la convierte en lista para recorrerla con un solo `for`. `histplot(bins=40)` dibuja con 40 barras. `axvline` traza una línea vertical en el valor indicado.

**Celda 33**

```python
# Asimetría de cada variable: 0 es simétrica, positiva es cola a la derecha
train[columnas_numericas].skew().round(2)
```

Asimetría de cada variable. `.skew()` da 0 si la distribución es simétrica, positivo si tiene cola a la derecha y negativo si la tiene a la izquierda. `Rainfall` da 9,97: casi todo en 0 con una cola muy larga.

Salida guardada:

```text
MinTemp          0.03
MaxTemp          0.25
Rainfall         9.97
WindGustSpeed    0.87
WindSpeed9am     0.77
WindSpeed3pm     0.60
Humidity9am     -0.49
Humidity3pm      0.02
Pressure9am     -0.11
Pressure3pm     -0.06
Temp9am          0.10
Temp3pm          0.27
dtype: float64
```


###### Qué muestran las distribuciones

**Celda 35**

```python
# Boxplots de cada variable separados por RainTomorrow
fig, axes = plt.subplots(3, 4, figsize=(16, 12))
axes = axes.flatten()

for i, col in enumerate(columnas_numericas):
    sns.boxplot(data=train, x='RainTomorrow', y=col, ax=axes[i], hue='RainTomorrow', order=['No', 'Yes'],
                palette='tab10', legend=False, flierprops=dict(markersize=2, alpha=0.4))
    axes[i].set_title(col, fontweight='bold')
    axes[i].set_xlabel('¿Llueve mañana?')
    axes[i].set_ylabel(f'{col} ({unidades[col]})')

plt.suptitle('Variables numéricas según RainTomorrow (train)', fontsize=16, fontweight='bold', y=1.01)
plt.tight_layout()
plt.subplots_adjust(bottom=0.07)
plt.figtext(0.5, 0.005, 'Figura 3. Boxplots de las variables numéricas separados por RainTomorrow.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Boxplots (Figura 3) de cada variable separados por clase de `RainTomorrow`, para ver qué variables distinguen los días previos a una lluvia.

`order=['No','Yes']` fija el orden de las cajas. `hue='RainTomorrow'` con `legend=False` es la forma de colorear por clase sin repetir la leyenda. `flierprops` achica los puntos de los outliers.


###### Qué variables separan las clases

**Celda 37**

```python
# Scatterplots de dos pares de variables, con una muestra de 5000 días de train
muestra = train.sample(5000, random_state=42)
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

sns.scatterplot(data=muestra, x='Humidity3pm', y='Pressure3pm', hue='RainTomorrow',
                hue_order=['No', 'Yes'], palette='tab10', alpha=0.5, s=12, ax=axes[0])
axes[0].set_title('Humidity3pm vs Pressure3pm')
axes[0].set_xlabel('Humidity3pm (%)')
axes[0].set_ylabel('Pressure3pm (hPa)')

sns.scatterplot(data=muestra, x='MaxTemp', y='Temp3pm', hue='RainTomorrow',
                hue_order=['No', 'Yes'], palette='tab10', alpha=0.5, s=12, ax=axes[1])
axes[1].set_title('MaxTemp vs Temp3pm')
axes[1].set_xlabel('MaxTemp (°C)')
axes[1].set_ylabel('Temp3pm (°C)')

plt.tight_layout()
plt.subplots_adjust(bottom=0.15)
plt.figtext(0.5, 0.01, 'Figura 4. Scatterplots entre pares de variables, coloreados por RainTomorrow.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Scatterplots (Figura 4) de dos pares de variables, coloreados por clase.

`train.sample(5000, random_state=42)` toma 5.000 filas al azar; `random_state` fija la semilla para que la muestra sea siempre la misma. Se usa una muestra porque graficar casi 100.000 puntos satura el gráfico.

**Celda 39**

```python
# Proporción de días con lluvia al día siguiente según si llovió hoy
pd.crosstab(train['RainToday'], train['RainTomorrow'], normalize='index').round(3)
```

Tabla de probabilidad condicional: de los días en que llovió hoy (o no), qué fracción tuvo lluvia mañana.

`pd.crosstab(..., normalize='index')` cuenta combinaciones y divide por el total de cada fila, así cada fila suma 1.

Salida guardada:

```text
RainTomorrow     No    Yes
RainToday
No            0.848  0.152
Yes           0.531  0.469
```


##### ¿Está balanceado el dataset?

No: en train llueve al día siguiente el 22,5 % de los días y hay 3,43 días secos por cada día con lluvia. Un modelo que diga siempre "no llueve" tendría 77,5 % de accuracy sin aprender nada, por eso se miran también el recall, la precisión y el F1.

**Celda 42**

```python
# Cantidad y porcentaje de cada clase, e Imbalance Ratio (mayoritaria / minoritaria)
for nombre, conjunto in [('Dataset limpio', df_clima), ('Train', train)]:
    conteo = conjunto['RainTomorrow'].value_counts()
    print(f"{nombre}: No = {conteo['No']} ({conteo['No'] / conteo.sum() * 100:.1f} %), "
          f"Yes = {conteo['Yes']} ({conteo['Yes'] / conteo.sum() * 100:.1f} %), IR = {conteo['No'] / conteo['Yes']:.2f}")
```

Cuenta los días con y sin lluvia en el dataset limpio y en train, y calcula el **Imbalance Ratio** (clase mayoritaria dividida por la minoritaria): 3,43 en train.

`value_counts()` cuenta cada clase; `conteo['No'] / conteo.sum()` da la proporción.

Salida guardada:

```text
Dataset limpio: No = 110038 (77.6 %), Yes = 31785 (22.4 %), IR = 3.46
Train: No = 76903 (77.5 %), Yes = 22390 (22.5 %), IR = 3.43
```

**Celda 43**

```python
# Gráfico de barras de la variable objetivo en train
plt.figure(figsize=(6, 4))
sns.countplot(data=train, x='RainTomorrow', hue='RainTomorrow', order=['No', 'Yes'], palette='tab10', legend=False)
plt.title('Clases de RainTomorrow (train)')
plt.xlabel('¿Llueve mañana?')
plt.ylabel('Cantidad de días')
plt.subplots_adjust(bottom=0.2)
plt.figtext(0.5, 0.01, 'Figura 5. Cantidad de días de cada clase de RainTomorrow en train.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Gráfico de barras (Figura 5) con la cantidad de días de cada clase. `sns.countplot` cuenta y dibuja en un solo paso.


##### Matriz de correlación

Hay pares casi duplicados (`MaxTemp` y `Temp3pm` 0,98; `Pressure9am` y `Pressure3pm` 0,96). Con el target, la relación más fuerte es `Humidity3pm` (0,45). No se elimina ninguna variable correlacionada: la regresión logística de scikit-learn ya trae regularización L2 por defecto.

**Celda 46**

```python
# Matriz de correlación de Pearson en train, con el target como 0/1
datos_corr = train[columnas_numericas].assign(RainTomorrow=(train['RainTomorrow'] == 'Yes').astype(int))
matriz_pearson = datos_corr.corr()

plt.figure(figsize=(11, 9))
sns.heatmap(matriz_pearson, annot=True, fmt='.2f', cmap='coolwarm', vmin=-1, vmax=1,
            linewidths=0.5, linecolor='white', cbar_kws={'shrink': .8, 'label': 'Coeficiente de correlación (sin unidad, de -1 a 1)'})
plt.title('Matriz de correlación de Pearson (train)')
plt.tight_layout()
plt.subplots_adjust(bottom=0.2)
plt.figtext(0.5, 0.01, 'Figura 6. Matriz de correlación de Pearson entre las variables numéricas y el target.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Matriz de correlación de Pearson (Figura 6).



- `.assign(RainTomorrow=(... == 'Yes').astype(int))` agrega el target como 0/1, porque la correlación necesita números.
- `.corr()` calcula la correlación de Pearson entre todos los pares de columnas.
- `sns.heatmap(..., annot=True, fmt='.2f', vmin=-1, vmax=1)` la dibuja con el valor en cada celda y la escala fija entre −1 y 1.

**Celda 47**

```python
# Pares de variables con |r| mayor o igual a 0.85
pares = matriz_pearson.where(np.triu(np.ones(matriz_pearson.shape, dtype=bool), k=1)).stack()
pares[pares.abs() >= 0.85].round(2)
```

Lista cada par de variables con correlación fuerte (|r| ≥ 0,85) una sola vez.

`np.triu(np.ones(...), k=1)` arma una máscara del triángulo superior sin la diagonal; `where(mascara)` deja solo esos valores y pone NaN en el resto; `.stack()` pasa la tabla a una serie y descarta los NaN. Sin esto, cada par saldría repetido (A con B y B con A) y la diagonal (cada variable con sí misma) aparecería con 1.

Salida guardada:

```text
MinTemp      Temp9am        0.89
MaxTemp      Temp9am        0.88
             Temp3pm        0.98
Pressure9am  Pressure3pm    0.96
Temp9am      Temp3pm        0.85
dtype: float64
```

**Celda 48**

```python
# Correlación de cada variable con el target, ordenada
matriz_pearson['RainTomorrow'].drop('RainTomorrow').sort_values().round(2)
```

Correlación de cada variable con el target, ordenada. `matriz['RainTomorrow']` toma esa columna, `.drop('RainTomorrow')` saca la correlación del target consigo mismo y `sort_values()` ordena de menor a mayor.

Salida guardada:

```text
Pressure9am     -0.25
Pressure3pm     -0.23
Temp3pm         -0.19
MaxTemp         -0.16
Temp9am         -0.03
WindSpeed3pm     0.08
MinTemp          0.09
WindSpeed9am     0.09
WindGustSpeed    0.23
Rainfall         0.24
Humidity9am      0.26
Humidity3pm      0.45
Name: RainTomorrow, dtype: float64
```


###### Conclusiones de la correlación


##### Escalado

Se estandarizan las 12 variables numéricas con `StandardScaler`, ajustado con train y aplicado a validación y test.

**Celda 51**

```python
# StandardScaler sobre las numéricas: se ajusta con train y se aplica a validación y test
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
train_esc, val_esc, test_esc = train.copy(), val.copy(), test.copy()
train_esc[columnas_numericas] = scaler.fit_transform(train[columnas_numericas])
val_esc[columnas_numericas] = scaler.transform(val[columnas_numericas])
test_esc[columnas_numericas] = scaler.transform(test[columnas_numericas])
```

Estandariza las 12 variables numéricas con `StandardScaler`: a cada valor le resta la media y lo divide por el desvío, y queda con media 0 y desvío 1.

Esta celda es el ejemplo central de `fit` contra `transform`:



- `scaler.fit_transform(train[...])` **aprende** la media y el desvío de train y **aplica** la transformación a train, en un solo paso.
- `scaler.transform(val[...])` y `scaler.transform(test[...])` **solo aplican** la media y el desvío ya aprendidos de train, sin recalcular.

Si se hiciera `fit` también con validación o test, el escalado usaría información que el modelo no debería conocer (fuga de datos).

Los nulos no afectan: `StandardScaler` los ignora al calcular y los deja como NaN.

`train_esc, val_esc, test_esc = train.copy(), val.copy(), test.copy()` crea tres copias de una sola vez; los originales quedan sin escalar.

**Celda 52**

```python
# Boxplots de train antes y después de escalar
fig, axes = plt.subplots(1, 2, figsize=(16, 6))

train[columnas_numericas].plot.box(ax=axes[0], patch_artist=True,
                                   boxprops=dict(facecolor='tab:blue', alpha=0.6), medianprops=dict(color='tab:red'))
axes[0].set_title('Antes de escalar', fontweight='bold')
axes[0].set_ylabel('Valor en su unidad original (°C, mm, km/h, %, hPa)')
axes[0].tick_params(axis='x', rotation=60)

train_esc[columnas_numericas].plot.box(ax=axes[1], patch_artist=True,
                                       boxprops=dict(facecolor='tab:green', alpha=0.6), medianprops=dict(color='tab:red'))
axes[1].set_title('Después de escalar (StandardScaler)', fontweight='bold')
axes[1].set_ylabel('Valor estandarizado (desvíos estándar de train)')
axes[1].tick_params(axis='x', rotation=60)

plt.tight_layout()
plt.subplots_adjust(bottom=0.25)
plt.figtext(0.5, 0.01, 'Figura 7. Variables numéricas de train antes y después de StandardScaler.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Boxplots de train antes y después de escalar (Figura 7). Se usa `DataFrame.plot.box(ax=...)` sobre cada eje; `patch_artist=True` permite colorear las cajas y `boxprops` y `medianprops` definen el color de la caja y de la mediana. `tick_params(rotation=60)` inclina los nombres del eje x.

**Celda 54**

```python
# Media y desvío de train después de escalar: tienen que dar 0 y 1
train_esc[columnas_numericas].agg(['mean', 'std']).round(3)
```

Verificación: después de escalar, cada variable de train tiene que dar media 0 y desvío 1. `.agg(['mean','std'])` calcula las dos cosas por columna. Aparece `-0.0` en algunas: es un cero con signo negativo por redondeo, no un error.

Salida guardada:

```text
      MinTemp  MaxTemp  Rainfall  WindGustSpeed  WindSpeed9am  WindSpeed3pm  \
mean      0.0     -0.0      -0.0            0.0          -0.0          -0.0
std       1.0      1.0       1.0            1.0           1.0           1.0
      Humidity9am  Humidity3pm  Pressure9am  Pressure3pm  Temp9am  Temp3pm
mean         -0.0         -0.0         -0.0         -0.0      0.0      0.0
std           1.0          1.0          1.0          1.0      1.0      1.0
```


##### Imputación de los nulos que quedan

Las numéricas se completan con la mediana por ciudad y mes (con respaldo en la ciudad y en todo train) y las categóricas con la moda de la ciudad. Se probó un ARIMA(1,0,1) con ciclo anual: imputa mejor (error de 0,635 contra 0,747 en valores escondidos), pero la regresión logística casi no lo nota (AUC 0,85634 contra 0,85641), así que se mantiene la mediana. KNN se descartó: trata cada día como independiente y puede tomar vecinos posteriores.

**Celda 56**

```python
# Nulos que quedan en cada conjunto
pd.DataFrame({'Train': train.isnull().sum(), 'Validación': val.isnull().sum(), 'Test': test.isnull().sum()}).query('Train > 0')
```

Cuenta los nulos que quedan en cada conjunto. Arma un `DataFrame` con tres columnas (una por conjunto) y `.query('Train > 0')` conserva solo las filas donde train tiene algún nulo.

Salida guardada:

```text
               Train  Validación  Test
MinTemp          294          36    64
MaxTemp          131          33    58
Rainfall         932         177   193
WindGustDir     6815        1104  1128
WindGustSpeed   6774        1085  1128
WindDir9am      7136        1302  1246
WindDir3pm      1845         681   939
WindSpeed9am     939          77    57
WindSpeed3pm     959         531   837
Humidity9am     1082         218   208
Humidity3pm     1013         923  1379
Pressure9am     9202        2377  2135
Pressure3pm     9168        2378  2139
Temp9am          605          18    21
Temp3pm          494         725  1216
RainToday        932         177   193
```


###### Cómo medimos la imputación

**Celda 58**

```python
# Medianas y modas, todo con train; las globales cubren ciudades o meses sin datos
columnas_categoricas = ['WindGustDir', 'WindDir9am', 'WindDir3pm', 'RainToday']
mediana_global = train_esc[columnas_numericas].median()
mediana_ciudad = train_esc.groupby('Location')[columnas_numericas].median()
mediana_ciudad_mes = train_esc.groupby(['Location', train_esc['Date'].dt.month])[columnas_numericas].median()
moda_ciudad = train.groupby('Location')[columnas_categoricas].agg(lambda s: s.mode().get(0))
moda_global = train[columnas_categoricas].mode().iloc[0]
```

Calcula, **solo con train**, los valores con los que se van a completar los nulos.


- `columnas_categoricas`: las tres direcciones de viento y `RainToday`.
- `mediana_global`: la mediana de cada variable numérica en todo train.
- `mediana_ciudad`: `groupby('Location')[cols].median()`, una fila por ciudad.
- `mediana_ciudad_mes`: lo mismo agrupando por ciudad y mes (`dt.month`).
- `moda_ciudad` y `moda_global`: el valor más frecuente de cada categórica, por ciudad y en general. `s.mode().get(0)` toma el primer valor más frecuente de cada grupo.

Las medianas y modas globales cubren los casos en que una ciudad o un mes no tiene datos en train. Las numéricas se calculan sobre `train_esc` (ya estandarizadas) y las categóricas sobre `train`.

**Celda 59**

```python
# Completa train, validación y test: numéricas con la mediana por ciudad y mes, categóricas con la moda de la ciudad
def completar():
    salida = []
    for d in [train_esc, val_esc, test_esc]:
        d = d.copy()
        por_ciudad = mediana_ciudad.reindex(d['Location']).set_axis(d.index)
        por_ciudad_mes = mediana_ciudad_mes.reindex(pd.MultiIndex.from_arrays([d['Location'], d['Date'].dt.month])).set_axis(d.index)
        d[columnas_numericas] = d[columnas_numericas].fillna(por_ciudad_mes).fillna(por_ciudad).fillna(mediana_global)
        d[columnas_categoricas] = (d[columnas_categoricas]
                                   .fillna(moda_ciudad.reindex(d['Location']).set_axis(d.index))
                                   .fillna(moda_global))
        salida.append(d)
    return salida

imputadas = {'Mediana por ciudad y mes': completar()}
```

Define `completar()` y la ejecuta: devuelve train, validación y test sin nulos.


- `mediana_ciudad.reindex(d['Location']).set_axis(d.index)` arma una tabla con una fila por día que contiene la mediana de su ciudad. `reindex` repite la fila de cada ciudad según la columna `Location` y `set_axis(d.index)` le pone el mismo índice que `d`, para que `fillna` pueda alinear. Con ciudad y mes se hace lo mismo usando un `MultiIndex`.
- `fillna(por_ciudad_mes).fillna(por_ciudad).fillna(mediana_global)` completa en cascada: primero la mediana de la ciudad y el mes, si no hay la de la ciudad y si tampoco, la global.
- Las categóricas se completan con la moda de la ciudad y, si no hay, con la global.
- La última línea guarda el resultado en el diccionario `imputadas`, al que después se agrega la variante con ARIMA.

**Celda 60**

```python
# Latitud y longitud aproximadas de cada ciudad (centro del pueblo o de la estación)
coordenadas = {
    'Adelaide': (-34.93, 138.60), 'Albany': (-35.02, 117.88), 'Albury': (-36.08, 146.92), 'AliceSprings': (-23.70, 133.88),
    'BadgerysCreek': (-33.88, 150.74), 'Ballarat': (-37.56, 143.85), 'Bendigo': (-36.76, 144.28), 'Brisbane': (-27.47, 153.03),
    'Cairns': (-16.92, 145.77), 'Canberra': (-35.28, 149.13), 'Cobar': (-31.50, 145.83), 'CoffsHarbour': (-30.30, 153.11),
    'Dartmoor': (-37.92, 141.28), 'Darwin': (-12.46, 130.84), 'GoldCoast': (-28.02, 153.40), 'Hobart': (-42.88, 147.33),
    'Katherine': (-14.47, 132.26), 'Launceston': (-41.44, 147.14), 'Melbourne': (-37.81, 144.96), 'MelbourneAirport': (-37.67, 144.84),
    'Mildura': (-34.19, 142.16), 'Moree': (-29.46, 149.84), 'MountGambier': (-37.83, 140.78), 'MountGinini': (-35.53, 148.77),
    'Newcastle': (-32.93, 151.78), 'Nhil': (-36.33, 141.65), 'NorahHead': (-33.28, 151.57), 'NorfolkIsland': (-29.03, 167.95),
    'Nuriootpa': (-34.47, 138.99), 'PearceRAAF': (-31.67, 116.02), 'Penrith': (-33.75, 150.69), 'Perth': (-31.95, 115.86),
    'PerthAirport': (-31.94, 115.97), 'Portland': (-38.35, 141.60), 'Richmond': (-33.60, 150.75), 'Sale': (-38.10, 147.07),
    'SalmonGums': (-32.98, 121.64), 'Sydney': (-33.87, 151.21), 'SydneyAirport': (-33.94, 151.17), 'Townsville': (-19.26, 146.82),
    'Tuggeranong': (-35.42, 149.09), 'Uluru': (-25.34, 131.04), 'WaggaWagga': (-35.12, 147.37), 'Walpole': (-34.98, 116.73),
    'Watsonia': (-37.71, 145.08), 'Williamtown': (-32.79, 151.84), 'Witchcliffe': (-34.03, 115.10), 'Wollongong': (-34.43, 150.89),
    'Woomera': (-31.20, 136.83),
}
coord = pd.DataFrame(coordenadas, index=['Latitud', 'Longitud']).T
escalador_coord = StandardScaler().fit(coord.reindex(train_esc['Location']))  # se ajusta con un renglón por día de train
```

Define la latitud y longitud de cada ciudad y ajusta un escalador para ellas.

`pd.DataFrame(coordenadas, index=['Latitud','Longitud']).T` arma una tabla con una fila por ciudad. `StandardScaler().fit(coord.reindex(train_esc['Location']))` repite cada ciudad tantas veces como días tiene en train y calcula media y desvío; solo `fit`, la transformación se aplica en `armar_X`. Se ajusta con train, igual que el resto.

**Celda 61**

```python
# Función que arma X: RainToday en 0 y 1, viento y mes con seno y coseno, y la ubicación con latitud y longitud
angulo = {d: 2 * np.pi * i / 16 for i, d in enumerate(['N', 'NNE', 'NE', 'ENE', 'E', 'ESE', 'SE', 'SSE', 'S', 'SSW', 'SW', 'WSW', 'W', 'WNW', 'NW', 'NNW'])}

def armar_X(conjuntos):
    salida = []
    for d in conjuntos:
        x = d.drop(columns=['RainTomorrow', 'Date', 'Location', 'WindGustDir', 'WindDir9am', 'WindDir3pm'])
        x['RainToday'] = (d['RainToday'] == 'Yes').astype(int)
        for col in ['WindGustDir', 'WindDir9am', 'WindDir3pm']:
            x[col + '_sin'] = np.sin(d[col].map(angulo))
            x[col + '_cos'] = np.cos(d[col].map(angulo))
        x['Mes_sin'] = np.sin(2 * np.pi * d['Date'].dt.month / 12)
        x['Mes_cos'] = np.cos(2 * np.pi * d['Date'].dt.month / 12)
        x[['Latitud', 'Longitud']] = escalador_coord.transform(coord.reindex(d['Location']))
        salida.append(x)
    return salida

y_train, y_val, y_test = [(d['RainTomorrow'] == 'Yes').astype(int) for d in [train_esc, val_esc, test_esc]]
```

Define `armar_X`, que convierte cada conjunto en la matriz de entrada del modelo.



- Saca las columnas que no entran: el target, la fecha, la ciudad y las tres direcciones de viento en texto.
- `RainToday` pasa a 1 (Yes) o 0 (No).
- Cada dirección de viento se codifica con seno y coseno de su ángulo. `angulo` asigna a las 16 direcciones ángulos equiespaciados (`2π · i / 16`), así N queda cerca de NNW, algo que un número del 0 al 15 no logra porque N y NNW estarían en extremos.
- El mes se codifica igual con `2π · mes / 12`, así diciembre queda cerca de enero.
- La ciudad se reemplaza por su latitud y longitud, ya estandarizadas con `transform`.
- Al final se arman `y_train`, `y_val` y `y_test` como 0/1.

**Celda 62**

```python
# La mediana con la regresión logística balanceada y la codificación completa, medida en validación
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score, f1_score

resultados_imp = {}
for metodo, conjuntos in imputadas.items():
    X_tr, X_va, _ = armar_X(conjuntos)
    modelo = LogisticRegression(max_iter=1000, class_weight='balanced', random_state=42).fit(X_tr, y_train)
    prob = modelo.predict_proba(X_va)[:, 1]
    resultados_imp[metodo] = {'AUC val': roc_auc_score(y_val, prob), 'F1 val': f1_score(y_val, prob >= 0.5)}
resultados_imp = pd.DataFrame(resultados_imp).T
resultados_imp.round(4)
```

Mide, en **validación**, cómo anda una regresión logística entrenada con los datos imputados con la mediana.


- `armar_X(conjuntos)` (celda 61) convierte los datos imputados en la matriz de entrada, y `LogisticRegression(max_iter=1000, class_weight='balanced', random_state=42).fit(...)` entrena el modelo con train.
- `predict_proba(X_va)[:, 1]` da la probabilidad de lluvia, y con ella se calculan el AUC (`roc_auc_score`) y el F1 con umbral 0,5.
- El resultado (AUC 0,8564 y F1 0,5984) es la referencia contra la que se compara el ARIMA.

Salida guardada:

```text
                          AUC val  F1 val
Mediana por ciudad y mes   0.8564  0.5984
```


###### Probamos también un ARIMA

**Celda 65**

```python
# ARIMA(1,0,1) con ciclo anual por ciudad y variable: los parámetros salen de train y cada día con nulo se predice con días anteriores
import warnings
from statsmodels.tsa.statespace.sarimax import SARIMAX

variables_arima = [c for c in columnas_numericas if c != 'Rainfall']
inicio = train_esc['Date'].min()

def ciclo(dias):
    t = (dias - inicio).days.to_numpy()
    return pd.DataFrame({'const': 1.0, 'seno': np.sin(2 * np.pi * t / 365.25), 'coseno': np.cos(2 * np.pi * t / 365.25)}, index=dias)

def serie(g, col, dias):
    return g.set_index('Date')[col].reindex(dias)

parametros = {}
with warnings.catch_warnings():
    warnings.simplefilter('ignore')
    for ciudad, g in train_esc.groupby('Location'):
        dias = pd.date_range(g['Date'].min(), g['Date'].max())
        for col in variables_arima:
            y = serie(g, col, dias)
            if y.notna().sum() >= 365:
                parametros[ciudad, col] = SARIMAX(y, exog=ciclo(dias), order=(1, 0, 1)).fit(disp=False).params.to_numpy()

def predecir(conjuntos):
    todo = pd.concat(conjuntos).sort_values(['Location', 'Date'])
    pred = pd.DataFrame(np.nan, index=todo.index, columns=variables_arima)
    with warnings.catch_warnings():
        warnings.simplefilter('ignore')
        for ciudad, g in todo.groupby('Location'):
            dias = pd.date_range(g['Date'].min(), g['Date'].max())
            for col in variables_arima:
                if (ciudad, col) in parametros:
                    filtro = SARIMAX(serie(g, col, dias), exog=ciclo(dias), order=(1, 0, 1)).filter(parametros[ciudad, col])
                    falta = g[col].isna().to_numpy()
                    pred.loc[g.index[falta], col] = filtro.get_prediction().predicted_mean.reindex(g['Date'][falta]).to_numpy()
    return pred

print('series ajustadas:', len(parametros), 'de', train_esc['Location'].nunique() * len(variables_arima))

sin_ajustar = [(ciudad, col) for ciudad in train_esc['Location'].unique() for col in variables_arima if (ciudad, col) not in parametros]
nulos_sin_ajustar = sum(train_esc.loc[train_esc['Location'] == ciudad, col].isna().sum() for ciudad, col in sin_ajustar)
print('series sin ajustar:', sin_ajustar)
print('nulos de train en esas series:', nulos_sin_ajustar, 'de', train_esc[variables_arima].isna().sum().sum())
```

Ajusta un ARIMA(1,0,1) con ciclo anual por cada ciudad y variable, usando solo train, y define cómo predecir los días con nulo.


- `variables_arima`: las 11 numéricas menos `Rainfall`, que es casi todo ceros.
- `ciclo(dias)`: arma tres columnas con una constante y el seno y el coseno de la fecha (período de 365,25 días). Es la forma de meter la estacionalidad anual con pocos parámetros.
- `serie(g, col, dias)`: la serie de una variable en una ciudad, con todos los días del calendario (`reindex`), de modo que los días sin dato quedan como NaN.
- Primer bloque: por cada ciudad y variable con al menos 365 datos, `SARIMAX(y, exog=ciclo(dias), order=(1, 0, 1)).fit()` estima los parámetros y los guarda en `parametros`. `order=(1, 0, 1)` significa un componente autorregresivo (AR), nada de diferenciación y un componente de media móvil (MA). `warnings` solo silencia los avisos de convergencia.
- `predecir(conjuntos)`: junta los tres conjuntos ordenados por ciudad y fecha, arma el mismo modelo con los parámetros ya estimados (`.filter(parametros[...])`, que no reajusta) y toma la predicción del filtro de Kalman en los días con nulo. Esa predicción usa solo días anteriores.
- Los `print` informan que se ajustaron 529 de 539 series. Las 10 que no se ajustaron (poca historia, o ciudades que no miden presión) concentran 20.317 de los 30.661 nulos de train, y esos quedan con la mediana.

Salida guardada:

```text
series ajustadas: 529 de 539
series sin ajustar: [('Newcastle', 'WindGustSpeed'), ('Newcastle', 'Pressure9am'), ('Newcastle', 'Pressure3pm'), ('Penrith', 'Pressure9am'), ('Penrith', 'Pressure3pm'), ('MountGinini', 'Pressure9am'), ('MountGinini', 'Pressure3pm'), ('Albany', 'WindGustSpeed'), ('SalmonGums', 'Pressure9am'), ('SalmonGums', 'Pressure3pm')]
nulos de train en esas series: 20317 de 30661
```

**Celda 67**

```python
# Esconde el 5 % de los valores conocidos de validación, los imputa con la mediana y con el ARIMA y mide el error contra el valor real
rng = np.random.default_rng(42)
mascara = pd.DataFrame(rng.random((len(val_esc), len(variables_arima))) < 0.05, index=val_esc.index, columns=variables_arima) & val_esc[variables_arima].notna()
oculto = val_esc.copy()
oculto[variables_arima] = val_esc[variables_arima].mask(mascara)

por_mes = mediana_ciudad_mes.reindex(pd.MultiIndex.from_arrays([val_esc['Location'], val_esc['Date'].dt.month])).set_axis(val_esc.index)
estimaciones = {'Mediana por ciudad y mes': por_mes.fillna(mediana_ciudad.reindex(val_esc['Location']).set_axis(val_esc.index)).fillna(mediana_global)[variables_arima],
                'ARIMA con ciclo anual': predecir([train_esc, oculto, test_esc]).reindex(val_esc.index)}

valida = mascara & estimaciones['ARIMA con ciclo anual'].notna()
errores = {n: (e - val_esc[variables_arima]).where(valida) ** 2 for n, e in estimaciones.items()}
tabla_error = pd.DataFrame({n: np.sqrt(e.mean()) for n, e in errores.items()}).T
tabla_error['Todas'] = [np.sqrt(e.stack().mean()) for e in errores.values()]
print('valores escondidos:', int(mascara.sum().sum()), '| comparados:', int(valida.sum().sum()))
tabla_error.round(3)
```

Compara la mediana y el ARIMA escondiendo valores conocidos de validación.


- `mascara` marca al azar un 5 % de las celdas (`rng.random(...) < 0.05`), solo donde hay dato real (`& val_esc[...].notna()`). `oculto` es validación con esas celdas puestas en NaN (`mask`).
- `estimaciones` guarda, para cada método, el valor que pondría en cada celda: la mediana (ciudad y mes, con respaldo en ciudad y global) o la predicción del ARIMA calculada sobre los datos con las celdas ocultas.
- `errores` es el error cuadrático en las celdas escondidas (`where(valida)`) y `tabla_error` el RMSE por variable, en desvíos estándar porque los datos están escalados, más el total en la columna `Todas`.
- Resultado: 0,635 para el ARIMA contra 0,747 para la mediana, y mejor en las 11 variables.

Salida guardada:

```text
valores escondidos: 11182 | comparados: 11182
                          MinTemp  MaxTemp  WindGustSpeed  WindSpeed9am  \
Mediana por ciudad y mes    0.493    0.578          0.902         0.843
ARIMA con ciclo anual       0.421    0.451          0.821         0.816
                          WindSpeed3pm  Humidity9am  Humidity3pm  Pressure9am  \
Mediana por ciudad y mes         0.818        0.831        0.793        0.826
ARIMA con ciclo anual            0.788        0.704        0.711        0.591
                          Pressure3pm  Temp9am  Temp3pm  Todas
Mediana por ciudad y mes        0.885    0.496    0.624  0.747
ARIMA con ciclo anual           0.599    0.394    0.510  0.635
```

**Celda 69**

```python
# Misma regresión logística balanceada con los datos imputados por el ARIMA, medida en validación junto a la mediana
originales = [train_esc, val_esc, test_esc]
pred = predecir(originales)
imputadas['ARIMA con ciclo anual'] = [b.assign(**{c: d[c].fillna(pred[c].reindex(d.index)).fillna(b[c]) for c in variables_arima})
                                      for d, b in zip(originales, imputadas['Mediana por ciudad y mes'])]
X_tr, X_va, _ = armar_X(imputadas['ARIMA con ciclo anual'])
modelo = LogisticRegression(max_iter=1000, class_weight='balanced', random_state=42).fit(X_tr, y_train)
prob = modelo.predict_proba(X_va)[:, 1]
resultados_imp.loc['ARIMA con ciclo anual'] = [roc_auc_score(y_val, prob), f1_score(y_val, prob >= 0.5)]
resultados_imp.round(5)
```

Entrena la misma regresión logística con los datos imputados por el ARIMA y la compara en validación.


- `pred = predecir(originales)` calcula las predicciones del ARIMA para los nulos de los tres conjuntos.
- `imputadas['ARIMA con ciclo anual'] = [...]` arma, para cada conjunto, una copia de la versión con mediana donde las 11 variables se completan con la predicción del ARIMA (`fillna(pred[c])`) y, si no la hay, queda el valor de la mediana (`.fillna(b[c])`).
- Después se entrena, se calculan AUC y F1 en validación y se agrega la fila a la tabla.
- Resultado: AUC 0,85634 contra 0,85641 de la mediana. No alcanza la regla de 0,001, así que se mantiene la mediana.

Salida guardada:

```text
                          AUC val   F1 val
Mediana por ciudad y mes  0.85641  0.59837
ARIMA con ciclo anual     0.85634  0.59841
```


###### Método elegido: mediana por ciudad y mes

**Celda 72**

```python
# Nos quedamos con la mediana por ciudad y mes
metodo_final = 'Mediana por ciudad y mes'
train_sin_imputar = train_esc.copy()
train_esc, val_esc, test_esc = imputadas[metodo_final]
print('Nulos restantes (train, validación, test):', [int(d.isnull().sum().sum()) for d in [train_esc, val_esc, test_esc]])
```

Fija el método elegido y reemplaza los conjuntos por sus versiones imputadas. Antes guarda `train_sin_imputar` para poder graficar el antes y el después. `d.isnull().sum().sum()` suma los nulos por columna y después el total; da 0 en los tres conjuntos.

Salida guardada:

```text
Nulos restantes (train, validación, test): [0, 0, 0]
```

**Celda 73**

```python
# Distribución antes y después de imputar en las tres variables con más nulos (en la escala de StandardScaler)
fig, axes = plt.subplots(1, 3, figsize=(16, 5))
for ax, col in zip(axes, ['Pressure9am', 'Pressure3pm', 'WindGustSpeed']):
    sns.histplot(train_esc[col], bins=40, ax=ax, color='tab:orange', label='Después de imputar')
    sns.histplot(train_sin_imputar[col].dropna(), bins=40, ax=ax, color='tab:blue', label='Antes de imputar')
    ax.set_title(col, fontweight='bold')
    ax.set_xlabel(f'{col} estandarizada (desvíos estándar de train)')
    ax.set_ylabel('Cantidad de días')
    ax.legend()
plt.tight_layout()
plt.subplots_adjust(bottom=0.15)
plt.figtext(0.5, 0.01, f'Figura 8. Distribución en train antes y después de imputar ({metodo_final}). Lo naranja que sobresale es lo imputado.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Histogramas superpuestos (Figura 8) de tres variables antes (azul) y después de imputar (naranja), en escala estandarizada: `Pressure9am`, `Pressure3pm` y `WindGustSpeed`. Lo naranja que sobresale es lo que agregó la imputación. En las presiones aparece una barra alta en el centro: son los días de las cuatro ciudades que no miden presión, que quedan con la mediana de todo train. `dropna()` saca los nulos del histograma "antes", que no se pueden graficar.


##### Codificación de las variables categóricas

Queda una matriz de 23 columnas: 13 numéricas (12 más `RainToday` en 0/1), 6 del viento, 2 del mes y 2 de la ubicación. La ciudad se reemplaza por latitud y longitud, y el mes y el viento por seno y coseno.

**Celda 76**

```python
# Ciudades sobre el mapa de Australia, coloreadas por la proporción de días con lluvia al día siguiente en train
import cartopy.crs as ccrs

lluvia_ciudad = (train_esc['RainTomorrow'] == 'Yes').groupby(train_esc['Location']).mean()
plt.figure(figsize=(10, 7))
ax = plt.axes(projection=ccrs.PlateCarree())
ax.set_extent([112, 170, -45, -9])
ax.coastlines(resolution='50m')
ax.gridlines(draw_labels=True, linewidth=0.3)
puntos = ax.scatter(coord.loc[lluvia_ciudad.index, 'Longitud'], coord.loc[lluvia_ciudad.index, 'Latitud'], c=lluvia_ciudad * 100,
                    cmap='YlGnBu', edgecolor='black', s=90, transform=ccrs.PlateCarree())
plt.colorbar(puntos, label='Días con lluvia al día siguiente (% de los días de train)', shrink=0.7)
plt.title('Ciudades del dataset')
plt.figtext(0.5, 0.05, 'Figura 9. Ciudades sobre el mapa de Australia, coloreadas por el porcentaje de días de lluvia en train.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Mapa de Australia con las ciudades (Figura 9), coloreadas por el porcentaje de días con lluvia al día siguiente en train.

`cartopy` dibuja mapas: `ccrs.PlateCarree()` es la proyección que usa longitud y latitud como ejes, `set_extent([lon_min, lon_max, lat_min, lat_max])` encuadra la zona, `coastlines` dibuja la costa y `gridlines` la grilla. La proporción por ciudad sale de `(RainTomorrow == 'Yes').groupby(Location).mean()` y `coord` aporta la latitud y longitud de cada ciudad. `ax.scatter(..., c=..., cmap='YlGnBu')` pinta cada punto según ese porcentaje y `plt.colorbar` agrega la escala.

**Celda 78**

```python
# Ciudades sobre el contorno de Australia que baja OSMPythonTools de OpenStreetMap, coloreadas por el porcentaje de las filas de train que aporta cada una
import re
import tempfile
from OSMPythonTools.nominatim import Nominatim
from OSMPythonTools.cachingStrategy import CachingStrategy, JSON

CachingStrategy.use(JSON, cacheDir=tempfile.gettempdir())
australia = Nominatim().query('Australia', wkt=True, params={'featureType': 'country', 'polygon_threshold': 0.05, 'limit': 1})

plt.figure(figsize=(10, 7))
for anillo in re.findall(r'\(([^()]+)\)', australia.wkt()):
    contorno = np.array(re.findall(r'(-?[\d.]+) (-?[\d.]+)', anillo), dtype=float)
    plt.plot(contorno[:, 0], contorno[:, 1], color='gray', linewidth=0.8)

aporte = train_esc['Location'].value_counts(normalize=True) * 100
puntos = plt.scatter(coord.loc[aporte.index, 'Longitud'], coord.loc[aporte.index, 'Latitud'], c=aporte,
                     cmap='Reds', edgecolor='black', s=90)
plt.colorbar(puntos, label='Filas de la ciudad (% de las filas de train)', shrink=0.7)
plt.xlim(112, 170)
plt.ylim(-45, -9)
plt.gca().set_aspect(1 / np.cos(np.radians(27)))
plt.xlabel('Longitud (°)')
plt.ylabel('Latitud (°)')
plt.title('Aporte de cada ciudad al dataset')
plt.figtext(0.5, 0.03, 'Figura 10. Ciudades sobre el contorno de Australia de OpenStreetMap, coloreadas por el porcentaje de las filas de train que aporta cada una.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Mapa con el contorno de Australia de OpenStreetMap (Figura 10), con cada ciudad coloreada por el porcentaje de filas de train que aporta.


- `Nominatim().query('Australia', wkt=True, ...)` le pide a OpenStreetMap el contorno del país como texto WKT (una lista de coordenadas por polígono). `CachingStrategy.use(JSON, ...)` guarda la respuesta en una carpeta temporal para no pedirla de nuevo.
- Los `re.findall` extraen del texto cada anillo del contorno y sus pares longitud-latitud, y `plt.plot` dibuja cada polígono.
- `train_esc['Location'].value_counts(normalize=True) * 100` da el porcentaje de filas de train de cada ciudad, que se usa para colorear (`cmap='Reds'`).
- `set_aspect(1 / np.cos(np.radians(27)))` corrige la distorsión del mapa: a esa latitud un grado de longitud mide menos que uno de latitud.

La primera vez necesita conexión a internet.

**Celda 80**

```python
# X de train, validación y test con todo en el modelo: viento, mes y ubicación
X_train_esc, X_val_esc, X_test_esc = armar_X([train_esc, val_esc, test_esc])
print('X_train:', X_train_esc.shape, ' X_val:', X_val_esc.shape, ' X_test:', X_test_esc.shape)
```

Arma las matrices finales de entrada para train, validación y test, con 23 columnas: 12 numéricas + `RainToday` (13), 6 de viento, 2 de mes y 2 de ubicación.

Salida guardada:

```text
X_train: (99293, 23)  X_val: (21298, 23)  X_test: (21232, 23)
```


#### Ítem 2: regresión logística

Se entrenan dos modelos con las mismas 23 columnas: uno con los valores por defecto (sin balancear) y otro con `class_weight='balanced'`.

**Celda 83**

```python
# Dos regresiones logísticas, una sin balancear y otra con class_weight='balanced', y la probabilidad de lluvia en cada conjunto
from sklearn.linear_model import LogisticRegression

modelos = {
    'Sin balancear': LogisticRegression(max_iter=1000, random_state=42),
    'Balanceado': LogisticRegression(max_iter=1000, class_weight='balanced', random_state=42),
}
for modelo in modelos.values():
    modelo.fit(X_train_esc, y_train)

prob = {nombre: {'Train': modelo.predict_proba(X_train_esc)[:, 1],
                 'Validación': modelo.predict_proba(X_val_esc)[:, 1],
                 'Test': modelo.predict_proba(X_test_esc)[:, 1]}
        for nombre, modelo in modelos.items()}
reales = {'Train': y_train, 'Validación': y_val, 'Test': y_test}
```

Entrena las dos regresiones logísticas y guarda las probabilidades.



- Una con los valores por defecto (sin balancear) y otra con `class_weight='balanced'`, que hace que equivocarse en un día de lluvia pese más.
- `.fit(X_train_esc, y_train)` es la única línea que **aprende**.
- Después, `predict_proba(...)[:, 1]` se aplica sobre train, validación y test con el mismo modelo ya entrenado, sin volver a ajustarlo.


##### Métricas

En test con umbral 0,5: el sin balancear tiene accuracy 0,832, recall 0,491 y F1 0,581, y el balanceado accuracy 0,772, recall 0,765 y F1 0,614. El AUC es casi igual (0,850 y 0,851).

**Celda 85**

```python
# Métricas para un umbral dado; la especificidad es el recall de la clase 0
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, roc_auc_score, confusion_matrix

def metricas(y_real, probabilidad, umbral=0.5):
    y_pred = (probabilidad >= umbral).astype(int)
    vn, fp, fn, vp = confusion_matrix(y_real, y_pred).ravel()
    return {'Accuracy': accuracy_score(y_real, y_pred),
            'Precision': precision_score(y_real, y_pred),
            'Recall': recall_score(y_real, y_pred),
            'Especificidad': vn / (vn + fp),
            'F1': f1_score(y_real, y_pred),
            'AUC': roc_auc_score(y_real, probabilidad)}
```

Define `metricas(y_real, probabilidad, umbral)`.



- `(probabilidad >= umbral).astype(int)` convierte probabilidades en predicción 0/1 con el umbral dado.
- `confusion_matrix(...).ravel()` aplana la matriz 2×2 en el orden: verdaderos negativos, falsos positivos, falsos negativos, verdaderos positivos.
- Accuracy, precisión, recall y F1 salen de `sklearn.metrics`. La **especificidad** `vn / (vn + fp)` es el recall de la clase 0.
- El AUC usa la probabilidad, no el umbral, por eso no cambia si se mueve el corte.

**Celda 86**

```python
# Métricas de los dos modelos con el umbral por defecto (0.5)
tabla_05 = pd.DataFrame({(nombre, conjunto): metricas(reales[conjunto], prob[nombre][conjunto])
                         for nombre in modelos for conjunto in reales}).T
tabla_05.round(3)
```

Tabla de métricas de los dos modelos en train, validación y test con umbral 0,5. El diccionario usa tuplas `(modelo, conjunto)` como clave y `.T` las convierte en el índice de dos niveles.

Salida guardada:

```text
                          Accuracy  Precision  Recall  Especificidad     F1  \
Sin balancear Train          0.842      0.721   0.490          0.945  0.583
              Validación     0.850      0.718   0.435          0.956  0.542
              Test           0.832      0.711   0.491          0.938  0.581
Balanceado    Train          0.782      0.512   0.761          0.789  0.612
              Validación     0.801      0.509   0.726          0.820  0.598
              Test           0.772      0.513   0.765          0.774  0.614
                            AUC
Sin balancear Train       0.859
              Validación  0.855
              Test        0.850
Balanceado    Train       0.859
              Validación  0.856
              Test        0.851
```

**Celda 87**

```python
# Matrices de confusión en test con umbral 0.5
fig, axes = plt.subplots(1, 2, figsize=(13, 5))
for ax, nombre in zip(axes, modelos):
    matriz = confusion_matrix(y_test, (prob[nombre]['Test'] >= 0.5).astype(int))
    sns.heatmap(matriz, annot=True, fmt='d', cmap='Blues', cbar=False, ax=ax,
                xticklabels=['No llueve', 'Llueve'], yticklabels=['No llueve', 'Llueve'])
    ax.set_xlabel('Predicción (cantidad de días)')
    ax.set_ylabel('Real (cantidad de días)')
    ax.set_title(f'Modelo {nombre} (umbral 0.5)')
plt.tight_layout()
plt.subplots_adjust(bottom=0.18)
plt.figtext(0.5, 0.01, 'Figura 11. Matrices de confusión en test de los dos modelos con umbral 0.5.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Matrices de confusión en test con umbral 0,5 (Figura 11). `sns.heatmap(matriz, annot=True, fmt='d')` escribe el conteo entero en cada celda. Las filas son el valor real y las columnas la predicción.


###### Lectura de las métricas y las matrices de confusión

**Celda 89**

```python
# Curvas ROC en test de los dos modelos (la del balanceado va punteada porque se superponen)
from sklearn.metrics import roc_curve

plt.figure(figsize=(7, 6))
for nombre in modelos:
    fpr, tpr, _ = roc_curve(y_test, prob[nombre]['Test'])
    plt.plot(fpr, tpr, lw=2, linestyle='-' if nombre == 'Sin balancear' else '--',
             label=f"{nombre} (AUC = {roc_auc_score(y_test, prob[nombre]['Test']):.3f})")
plt.plot([0, 1], [0, 1], color='gray', linestyle='--', label='Azar')
plt.xlabel('Tasa de falsos positivos, FPR (proporción de 0 a 1)')
plt.ylabel('Tasa de verdaderos positivos, TPR (proporción de 0 a 1)')
plt.title('Curva ROC en test')
plt.legend(loc='lower right')
plt.subplots_adjust(bottom=0.15)
plt.figtext(0.5, 0.01, 'Figura 12. Curvas ROC en test de los dos modelos.', ha='center', fontsize=9, style='italic')
plt.show()
```

Curvas ROC en test de los dos modelos (Figura 12). `roc_curve(y, prob)` devuelve la tasa de falsos positivos, la de verdaderos positivos y los umbrales que generan cada punto. La del modelo balanceado va punteada porque se superpone con la otra.


##### ¿Es 0,5 el mejor umbral?

El umbral se busca en validación: el punto de la curva ROC más cercano a (0, 1). Da 0,193 para el sin balancear y 0,458 para el balanceado, y con eso los dos modelos quedan casi iguales: balancear con `class_weight` equivale a mover el umbral.

**Celda 91**

```python
# Umbral más cercano al punto (0, 1) de la curva ROC, buscado en validación
umbral_optimo = {}
plt.figure(figsize=(7, 6))
for nombre in modelos:
    fpr, tpr, umbrales = roc_curve(y_val, prob[nombre]['Validación'])
    distancia = np.sqrt(fpr ** 2 + (1 - tpr) ** 2)
    mejor = np.argmin(distancia)
    umbral_optimo[nombre] = umbrales[mejor]
    plt.plot(fpr, tpr, lw=2, linestyle='-' if nombre == 'Sin balancear' else '--', label=f'{nombre}: umbral {umbrales[mejor]:.3f}')
    plt.scatter(fpr[mejor], tpr[mejor], s=80, zorder=3, edgecolor='black')
    print(f'{nombre}: umbral = {umbrales[mejor]:.3f}  (FPR = {fpr[mejor]:.3f}, TPR = {tpr[mejor]:.3f})')
plt.plot([0, 1], [0, 1], color='gray', linestyle='--')
plt.xlabel('Tasa de falsos positivos, FPR (proporción de 0 a 1)')
plt.ylabel('Tasa de verdaderos positivos, TPR (proporción de 0 a 1)')
plt.title('Curva ROC en validación y punto más cercano a (0, 1)')
plt.legend(loc='lower right')
plt.subplots_adjust(bottom=0.15)
plt.figtext(0.5, 0.01, 'Figura 13. Curvas ROC en validación con el umbral elegido marcado.', ha='center', fontsize=9, style='italic')
plt.show()
```

Busca el umbral óptimo en **validación**, no en test.

En la curva ROC se calcula, para cada punto, la distancia al (0, 1): `sqrt(fpr² + (1 − tpr)²)`. `np.argmin` da la posición de la menor distancia y `umbrales[mejor]` es el umbral de ese punto. Resultado: 0,193 sin balancear y 0,458 balanceado. El umbral es un hiperparámetro, por eso no se elige mirando test.

Salida guardada:

```text
Sin balancear: umbral = 0.193  (FPR = 0.222, TPR = 0.772)
Balanceado: umbral = 0.458  (FPR = 0.212, TPR = 0.764)
```

**Celda 92**

```python
# Métricas en test con 0.5 y con el umbral elegido en validación
tabla_umbral = pd.DataFrame({(nombre, f'{umbral:.3f}'): metricas(y_test, prob[nombre]['Test'], umbral)
                             for nombre in modelos for umbral in [0.5, umbral_optimo[nombre]]}).T
tabla_umbral.round(3)
```

Compara las métricas en test con el umbral 0,5 y con el elegido en validación. Con el umbral bajo sube el recall (0,80) y baja la precisión (0,48).

Salida guardada:

```text
                     Accuracy  Precision  Recall  Especificidad     F1    AUC
Sin balancear 0.500     0.832      0.711   0.491          0.938  0.581  0.850
              0.193     0.743      0.475   0.803          0.724  0.597  0.850
Balanceado    0.500     0.772      0.513   0.765          0.774  0.614  0.851
              0.458     0.749      0.482   0.798          0.733  0.601  0.851
```

**Celda 93**

```python
# Matrices de confusión en test con el umbral elegido
fig, axes = plt.subplots(1, 2, figsize=(13, 5))
for ax, nombre in zip(axes, modelos):
    matriz = confusion_matrix(y_test, (prob[nombre]['Test'] >= umbral_optimo[nombre]).astype(int))
    sns.heatmap(matriz, annot=True, fmt='d', cmap='Blues', cbar=False, ax=ax,
                xticklabels=['No llueve', 'Llueve'], yticklabels=['No llueve', 'Llueve'])
    ax.set_xlabel('Predicción (cantidad de días)')
    ax.set_ylabel('Real (cantidad de días)')
    ax.set_title(f'Modelo {nombre} (umbral {umbral_optimo[nombre]:.3f})')
plt.tight_layout()
plt.subplots_adjust(bottom=0.18)
plt.figtext(0.5, 0.01, 'Figura 14. Matrices de confusión en test con el umbral elegido en validación.',
            ha='center', fontsize=9, style='italic')
plt.show()
```

Matrices de confusión en test con el umbral elegido (Figura 14).


##### ¿Conseguimos un buen fitting?

Las métricas de train y de test son casi iguales (F1 de 0,603 y 0,601 en el balanceado), así que no hay sobreajuste.

**Celda 96**

```python
# Train contra test con el umbral elegido, para ver si hay sobreajuste
tabla_fit = pd.DataFrame({(nombre, conjunto): metricas(reales[conjunto], prob[nombre][conjunto], umbral_optimo[nombre])
                          for nombre in modelos for conjunto in ['Train', 'Test']}).T
tabla_fit.round(3)
```

Compara train contra test con el umbral elegido para ver si hay sobreajuste. Las métricas son casi iguales (F1 0,603 contra 0,601 en el balanceado), así que no lo hay.

Salida guardada:

```text
                     Accuracy  Precision  Recall  Especificidad     F1    AUC
Sin balancear Train     0.759      0.479   0.800          0.747  0.599  0.859
              Test      0.743      0.475   0.803          0.724  0.597  0.850
Balanceado    Train     0.763      0.485   0.796          0.754  0.603  0.859
              Test      0.749      0.482   0.798          0.733  0.601  0.851
```

**Celda 98**

```python
# Coeficientes del modelo sin balancear: las 10 variables con más peso
coef = pd.Series(modelos['Sin balancear'].coef_[0], index=X_train_esc.columns)
coef.sort_values(key=abs, ascending=False).head(10).round(3)
```

Coeficientes del modelo sin balancear. `coef_[0]` es el arreglo de coeficientes y se le ponen los nombres de las columnas con `pd.Series(..., index=...)`. `sort_values(key=abs, ascending=False).head(10)` ordena por valor absoluto y muestra los 10 mayores. Un coeficiente positivo sube la probabilidad de lluvia cuando la variable (estandarizada) sube.

Salida guardada:

```text
Humidity3pm      1.249
Pressure3pm     -1.148
Pressure9am      0.743
WindGustSpeed    0.663
RainToday        0.520
MinTemp          0.339
Mes_cos         -0.315
Latitud         -0.228
WindSpeed3pm    -0.223
Mes_sin         -0.201
dtype: float64
```


#### Ítem 3: modelo base

Pronóstico ingenuo: mañana llueve si hoy llovió. En test da accuracy 0,741, recall 0,449, F1 0,451 y AUC 0,640. La regresión logística balanceada lo supera (F1 0,614 y AUC 0,851).

**Celda 101**

```python
# Modelo base: mañana llueve si hoy llovió. No se entrena nada, se usa RainToday como predicción
ingenuo = {'Train': X_train_esc['RainToday'], 'Validación': X_val_esc['RainToday'], 'Test': X_test_esc['RainToday']}
tabla_ingenuo = pd.DataFrame({conjunto: metricas(reales[conjunto], ingenuo[conjunto]) for conjunto in reales}).T
tabla_ingenuo.round(3)
```

Modelo base: no se entrena nada. Se usa la columna `RainToday` (0/1) directamente como predicción de mañana y se mide con la misma función `metricas`.

El AUC da 0,64 y no 0,5 porque una predicción 0/1 como "puntaje" da un AUC igual al promedio de recall y especificidad, y ese promedio supera 0,5 porque saber si hoy llovió informa sobre mañana.

Salida guardada:

```text
            Accuracy  Precision  Recall  Especificidad     F1    AUC
Train          0.761      0.469   0.464          0.847  0.466  0.655
Validación     0.775      0.449   0.446          0.860  0.447  0.653
Test           0.741      0.453   0.449          0.832  0.451  0.640
```

**Celda 102**

```python
# Matriz de confusión del modelo base en test
plt.figure(figsize=(6, 5))
sns.heatmap(confusion_matrix(y_test, ingenuo['Test']), annot=True, fmt='d', cmap='Blues', cbar=False,
            xticklabels=['No llueve', 'Llueve'], yticklabels=['No llueve', 'Llueve'])
plt.xlabel('Predicción (cantidad de días)')
plt.ylabel('Real (cantidad de días)')
plt.title('Modelo base: mañana llueve si hoy llovió')
plt.subplots_adjust(bottom=0.15)
plt.figtext(0.5, 0.01, 'Figura 15. Matriz de confusión del modelo base en test.', ha='center', fontsize=9, style='italic')
plt.show()
```

Matriz de confusión del modelo base en test (Figura 15).


#### Ítem 4: optimización de hiperparámetros

Los hiperparámetros se fijan antes de entrenar, mientras que los coeficientes salen del entrenamiento. Se optimizan `C`, `l1_ratio` y `class_weight` con el AUC en validación.


##### ¿Corresponde la validación cruzada k-folds?

No: las partes al azar mezclan días futuros con el entrenamiento. Igual se probó: AUC de 0,8581 con k-folds al azar contra 0,8549 con el corte por fecha, o sea que k-folds da una medida más optimista.

**Celda 106**

```python
# AUC con k-folds al azar (5 partes) sobre train y validación juntos, contra el AUC del corte por fecha del ítem 2
from sklearn.model_selection import KFold, cross_val_score

X_tv = pd.concat([X_train_esc, X_val_esc])
y_tv = pd.concat([y_train, y_val])
kfold = KFold(n_splits=5, shuffle=True, random_state=42)
auc_kfold = cross_val_score(LogisticRegression(max_iter=1000, random_state=42), X_tv, y_tv, cv=kfold, scoring='roc_auc')

print('AUC de cada parte:', auc_kfold.round(4))
print(f"k-folds al azar:  {auc_kfold.mean():.4f} ± {auc_kfold.std():.4f}")
print(f"Corte por fecha:  {roc_auc_score(y_val, prob['Sin balancear']['Validación']):.4f}")
```

Prueba la validación cruzada k-folds con 5 partes al azar para ver cuánto difiere del corte por fecha.


- `pd.concat([X_train_esc, X_val_esc])` junta train y validación en `X_tv` (y lo mismo con `y_tv`).
- `KFold(n_splits=5, shuffle=True, random_state=42)` divide en 5 partes mezclando las filas al azar.
- `cross_val_score(modelo, X_tv, y_tv, cv=kfold, scoring='roc_auc')` entrena 5 veces con 4 partes, mide el AUC en la parte que queda y devuelve los 5 valores.
- Se imprime el AUC de cada parte, su promedio con el desvío, y el AUC del corte por fecha para comparar: 0,8581 ± 0,0019 contra 0,8549.

Salida guardada:

```text
AUC de cada parte: [0.8609 0.8592 0.8579 0.8568 0.8556]
k-folds al azar:  0.8581 ± 0.0019
Corte por fecha:  0.8549
```


##### Búsqueda con grid search

Son 36 combinaciones. La mejor es `C=10`, `l1_ratio=1` y balanceado, con AUC 0,85639, pero hay una zona plana y no hay un ganador claro.

**Celda 109**

```python
# Grid search: todas las combinaciones de C, l1_ratio y class_weight, entrenando con train y midiendo el AUC en validación
from sklearn.model_selection import GridSearchCV

split_temporal = [(np.arange(len(X_train_esc)), np.arange(len(X_train_esc), len(X_tv)))]
grilla = {'C': [0.001, 0.01, 0.1, 1, 10, 100],
          'l1_ratio': [0, 0.5, 1],
          'class_weight': [None, 'balanced']}

grid_search = GridSearchCV(LogisticRegression(solver='saga', max_iter=1000, random_state=42), grilla,
                           cv=split_temporal, scoring='roc_auc', refit=False, n_jobs=-1)
grid_search.fit(X_tv, y_tv)
print('Mejor combinación:', grid_search.best_params_)
print(f'AUC en validación: {grid_search.best_score_:.5f}')
```

Grid search: entrena una regresión logística por cada combinación de `C` (6 valores), `l1_ratio` (3) y `class_weight` (2), o sea 36 modelos.


- `split_temporal` es una lista con un único corte: los índices de train para entrenar y los de validación para medir. Se le pasa a `cv=` en lugar de k-folds para respetar el orden en el tiempo.
- `solver='saga'` es el que acepta los tres tipos de castigo (L1, L2 y la mezcla). `scoring='roc_auc'` es la métrica. `refit=False` evita que reentrene al final con todos los datos, porque validación hace falta sin usar para elegir el umbral. `n_jobs=-1` usa todos los núcleos del procesador.
- `best_params_` y `best_score_` dan la mejor combinación (`C=10`, `l1_ratio=1`, balanceado) y su AUC: 0,85639.

Salida guardada:

```text
Mejor combinación: {'C': 10, 'class_weight': 'balanced', 'l1_ratio': 1}
AUC en validación: 0.85639
```

**Celda 110**

```python
# Las 36 combinaciones ordenadas por AUC de validación (se muestran las 10 mejores)
resultados_grid = pd.DataFrame(grid_search.cv_results_)[['param_C', 'param_l1_ratio', 'param_class_weight', 'mean_test_score']]
resultados_grid.sort_values('mean_test_score', ascending=False).head(10).round(5)
```

Ordena los 36 resultados por AUC y muestra los 10 mejores. `cv_results_` es el registro de la búsqueda, con un renglón por combinación. Se arma un `DataFrame` con las columnas de los hiperparámetros y el puntaje promedio, y `sort_values(..., ascending=False).head(10)` ordena de mayor a menor. Se ve que varias combinaciones empatan en 0,85639.

Salida guardada:

```text
    param_C  param_l1_ratio param_class_weight  mean_test_score
29     10.0             1.0           balanced          0.85639
34    100.0             0.5           balanced          0.85639
35    100.0             1.0           balanced          0.85639
33    100.0             0.0           balanced          0.85639
28     10.0             0.5           balanced          0.85639
27     10.0             0.0           balanced          0.85639
23      1.0             1.0           balanced          0.85639
22      1.0             0.5           balanced          0.85639
21      1.0             0.0           balanced          0.85639
17      0.1             1.0           balanced          0.85636
```

**Celda 111**

```python
# AUC de validación según C, una curva por l1_ratio, sin balancear y balanceado
balanceado = resultados_grid['param_class_weight'] == 'balanced'
fig, axes = plt.subplots(1, 2, figsize=(13, 5), sharey=True)
for ax, es_balanceado, titulo in zip(axes, [False, True], ['Sin balancear', 'Balanceado']):
    for l1 in grilla['l1_ratio']:
        filas = resultados_grid[(resultados_grid['param_l1_ratio'] == l1) & (balanceado == es_balanceado)]
        ax.plot(filas['param_C'].astype(float), filas['mean_test_score'], marker='o', label=f'l1_ratio = {l1}')
    ax.set_xscale('log')
    ax.set_xlabel('C (escala log; más chico es más regularización)')
    ax.set_title(titulo)
    ax.legend()
axes[0].set_ylabel('AUC en validación')
plt.tight_layout()
plt.subplots_adjust(bottom=0.2)
plt.figtext(0.5, 0.01, 'Figura 16. AUC en validación de las 36 combinaciones de la grilla según C.', ha='center', fontsize=9, style='italic')
plt.show()
```

Gráfico (Figura 16) del AUC de validación según `C`, con una curva por cada valor de `l1_ratio`, separando sin balancear (izquierda) y balanceado (derecha). `balanceado` es una máscara que separa las filas de cada gráfico, `set_xscale('log')` pone `C` en escala logarítmica y `sharey=True` hace que los dos gráficos compartan el eje vertical para poder compararlos.


##### Comparación con Optuna

50 pruebas con semilla fija. Llega al mismo AUC (0,85639) con otra combinación: `C` cerca de 3,5, `l1_ratio` de 0,79 y balanceado.

**Celda 114**

```python
# Optuna: 50 ensayos que eligen C (en escala logarítmica), l1_ratio y class_weight; cada ensayo entrena con train y devuelve el AUC de validación
import optuna

def objetivo(trial):
    modelo = LogisticRegression(C=10 ** trial.suggest_float('log10_C', -3, 2),
                                l1_ratio=trial.suggest_float('l1_ratio', 0, 1),
                                class_weight=trial.suggest_categorical('class_weight', ['balanced', None]),
                                solver='saga', max_iter=1000, random_state=42)
    modelo.fit(X_train_esc, y_train)
    return roc_auc_score(y_val, modelo.predict_proba(X_val_esc)[:, 1])

estudio = optuna.create_study(direction='maximize', sampler=optuna.samplers.TPESampler(seed=42))
estudio.optimize(objetivo, n_trials=50)
print('Mejor combinación:', estudio.best_params)
print(f'AUC en validación: {estudio.best_value:.5f}')
```

Optuna: una búsqueda que, después de cada prueba, elige la siguiente cerca de las combinaciones que anduvieron mejor.

- `objetivo(trial)` es la función que Optuna llama en cada ensayo. `trial.suggest_float('log10_C', -3, 2)` propone el exponente de `C` (entre 0,001 y 100, en escala logarítmica), `suggest_float('l1_ratio', 0, 1)` un valor continuo y `suggest_categorical('class_weight', [...])` una opción. Entrena con train y devuelve el AUC en validación.
- `create_study(direction='maximize', sampler=optuna.samplers.TPESampler(seed=42))` crea el estudio (se busca el AUC más alto). `TPESampler` es el algoritmo bayesiano que elige cada prueba y `seed=42` fija su azar para que el resultado se repita entre corridas. `optimize(objetivo, n_trials=50)` hace 50 ensayos.
- Con la semilla fija la mejor combinación es siempre la misma: `log10_C` de 0,548, `l1_ratio` de 0,785 y balanceado, con AUC de 0,85639, igual que el grid search.

Salida guardada:

```text
[I 2026-11-16 19:26:46,370] A new study created in memory with name: no-name-e34e0d32-216f-488b-918e-625ff086fb13
Mejor combinación: {'log10_C': 0.548217245528113, 'l1_ratio': 0.7851556006083719, 'class_weight': 'balanced'}
AUC en validación: 0.85639
```

**Celda 115**

```python
# Grid search contra Optuna: mejor AUC de validación y cantidad de modelos entrenados
pd.DataFrame({'AUC en validación': [grid_search.best_score_, estudio.best_value],
              'Modelos entrenados': [len(resultados_grid), 50]},
             index=['Grid search', 'Optuna']).round(5)
```

Tabla que compara grid search y Optuna: mejor AUC de validación (0,85639 en ambos) y cantidad de modelos entrenados (36 y 50).

Salida guardada:

```text
             AUC en validación  Modelos entrenados
Grid search            0.85639                  36
Optuna                 0.85639                  50
```


##### Modelo optimizado contra los anteriores

El modelo optimizado da en test lo mismo que el balanceado del ítem 2 (AUC 0,850 y F1 0,614 con umbral 0,5): optimizar no mejora la regresión logística.

**Celda 118**

```python
# Modelo con los hiperparámetros del grid search, entrenado solo con train como en el ítem 2, y su umbral buscado en validación
modelo_opt = LogisticRegression(**grid_search.best_params_, solver='saga', max_iter=1000, random_state=42).fit(X_train_esc, y_train)
prob_opt = {'Validación': modelo_opt.predict_proba(X_val_esc)[:, 1], 'Test': modelo_opt.predict_proba(X_test_esc)[:, 1]}

fpr, tpr, umbrales = roc_curve(y_val, prob_opt['Validación'])
umbral_opt = umbrales[np.argmin(np.sqrt(fpr ** 2 + (1 - tpr) ** 2))]
print(f'Umbral elegido en validación: {umbral_opt:.3f}')
```

Entrena el modelo final del ítem 4 y busca su umbral.


- `LogisticRegression(**grid_search.best_params_, solver='saga', ...)` usa los hiperparámetros ganadores (`**` desempaqueta el diccionario como argumentos) y se entrena solo con train.
- `prob_opt` guarda las probabilidades en validación y test, calculadas con el modelo ya entrenado.
- El umbral se busca en validación con el mismo criterio del ítem 2: el punto de la curva ROC más cercano a (0, 1). Da 0,458.

Salida guardada:

```text
Umbral elegido en validación: 0.458
```

**Celda 119**

```python
# Métricas en test del modelo optimizado, los dos modelos del ítem 2 y el modelo base
tabla_final = pd.DataFrame({
    'Optimizado (0.5)': metricas(y_test, prob_opt['Test']),
    f'Optimizado ({umbral_opt:.3f})': metricas(y_test, prob_opt['Test'], umbral_opt),
    'Sin balancear (0.5)': metricas(y_test, prob['Sin balancear']['Test']),
    f"Sin balancear ({umbral_optimo['Sin balancear']:.3f})": metricas(y_test, prob['Sin balancear']['Test'], umbral_optimo['Sin balancear']),
    'Balanceado (0.5)': metricas(y_test, prob['Balanceado']['Test']),
    f"Balanceado ({umbral_optimo['Balanceado']:.3f})": metricas(y_test, prob['Balanceado']['Test'], umbral_optimo['Balanceado']),
    'Modelo base': metricas(y_test, ingenuo['Test'])}).T
tabla_final.round(3)
```

Tabla final en test de siete configuraciones: el modelo optimizado, los dos del ítem 2 (cada uno con umbral 0,5 y con su umbral elegido) y el modelo base. Se arma con la función `metricas` y `.T` pone cada configuración en una fila. El modelo optimizado da lo mismo que el balanceado: F1 de 0,614 con umbral 0,5 y AUC de 0,850.

Salida guardada:

```text
                       Accuracy  Precision  Recall  Especificidad     F1  \
Optimizado (0.5)          0.772      0.513   0.765          0.774  0.614
Optimizado (0.458)        0.749      0.483   0.798          0.734  0.601
Sin balancear (0.5)       0.832      0.711   0.491          0.938  0.581
Sin balancear (0.193)     0.743      0.475   0.803          0.724  0.597
Balanceado (0.5)          0.772      0.513   0.765          0.774  0.614
Balanceado (0.458)        0.749      0.482   0.798          0.733  0.601
Modelo base               0.741      0.453   0.449          0.832  0.451
                         AUC
Optimizado (0.5)       0.850
Optimizado (0.458)     0.850
Sin balancear (0.5)    0.850
Sin balancear (0.193)  0.850
Balanceado (0.5)       0.851
Balanceado (0.458)     0.851
Modelo base            0.640
```


#### Ítem 5: explicabilidad con SHAP

SHAP reparte, para cada predicción, la diferencia entre lo que predice el modelo ese día y lo que predice en promedio. Explica la regresión logística balanceada con `LinearExplainer` (valor base de −0,42 en log-odds).

**Celda 122**

```python
# Explainer SHAP de la regresión logística balanceada, con train de referencia, y valores SHAP de todo test
import shap

feature_names = X_train_esc.columns.values
explainer = shap.LinearExplainer(modelos['Balanceado'], X_train_esc)
shap_values = explainer.shap_values(X_test_esc)
print('Valores SHAP:', shap_values.shape, ' valor base:', round(float(explainer.expected_value), 3))
```

Prepara SHAP para explicar la regresión logística balanceada.


- `shap.LinearExplainer(modelo, X_train_esc)` es el explicador para modelos lineales. Usa train como referencia para saber qué es una predicción "promedio".
- `explainer.shap_values(X_test_esc)` calcula, para cada día de test y cada variable, cuánto empuja la predicción: una matriz de 21.232 días por 23 variables.
- `explainer.expected_value` es el valor base (−0,42): lo que el modelo predice en promedio, en log-odds.
- El aviso que aparece es de SHAP: para la referencia usa una submuestra de 100 días de train.

Salida guardada:

```text
Background dataset has 99293 samples but max_samples=100. Subsampling to 100 samples for SHAP value computation. To use all samples, set max_samples=99293 when initializing the masker.
Valores SHAP: (21232, 23)  valor base: -0.42
```


##### Interpretabilidad local

Dos días de Albury: el 29/4/2016 (llovió y el modelo acertó, con probabilidad 0,913) y el 17/4/2016 (llovió y el modelo no lo detectó, con 0,109). En el acierto pesa sobre todo `Humidity3pm`.

**Celda 124**

```python
# Un día de test en el que llovió y el modelo lo detecta, y otro en el que llovió y no lo detecta
prediccion = prob['Balanceado']['Test'] >= 0.5
llovio = y_test.to_numpy() == 1
acierto = np.where(llovio & prediccion)[0][0]
error = np.where(llovio & ~prediccion)[0][0]

for nombre, i in [('Acierto', acierto), ('Error', error)]:
    print(f"{nombre}: fila {i} de test, {test.iloc[i]['Location']}, {test.iloc[i]['Date'].date()}, probabilidad de lluvia {prob['Balanceado']['Test'][i]:.3f}")
```

Elige dos días de test para explicar: uno en que llovió y el modelo lo detectó (acierto) y otro en que llovió y no lo detectó (error).


- `prediccion` es la predicción 0/1 con umbral 0,5 y `llovio` marca los días con lluvia real.
- `np.where(llovio & prediccion)[0][0]` da la posición del primer día que cumple las dos condiciones (acierto). Con `llovio & ~prediccion` (`~` niega) da el primero que llovió y no se detectó (error).
- Los `print` muestran ciudad, fecha y probabilidad de cada uno: Albury, 29/04/2016 con 0,913 y Albury, 17/04/2016 con 0,109.

Salida guardada:

```text
Acierto: fila 21 de test, Albury, 2016-04-29, probabilidad de lluvia 0.913
Error: fila 9 de test, Albury, 2016-04-17, probabilidad de lluvia 0.109
```

**Celda 126**

```python
# Force plot del día que el modelo acierta
shap.force_plot(explainer.expected_value, shap_values[acierto], X_test_esc.iloc[acierto],
                feature_names=feature_names, matplotlib=True, figsize=(18, 4), text_rotation=45)
```

Force plot del día de acierto (explicación local). `shap.force_plot(valor_base, shap_values[acierto], datos_del_día, matplotlib=True)` dibuja una barra que parte del valor base: en rojo, lo que empuja hacia "llueve" y en azul, lo que empuja hacia "no llueve". El largo de cada bloque es el tamaño del aporte.

**Celda 128**

```python
# Waterfall del mismo día, con las contribuciones ordenadas
explicacion_acierto = shap.Explanation(values=shap_values[acierto], base_values=explainer.expected_value,
                                       data=X_test_esc.iloc[acierto].values, feature_names=feature_names)
shap.plots.waterfall(explicacion_acierto)
```

Waterfall del mismo día. Se arma un objeto `shap.Explanation` con los valores SHAP, el valor base y los datos del día, y `shap.plots.waterfall` muestra las variables ordenadas por aporte, desde el valor base hasta la predicción final.

**Celda 130**

```python
# Waterfall del día que el modelo no detecta
explicacion_error = shap.Explanation(values=shap_values[error], base_values=explainer.expected_value,
                                     data=X_test_esc.iloc[error].values, feature_names=feature_names)
shap.plots.waterfall(explicacion_error)
```

Waterfall del día de error: el mismo gráfico, para el día en que llovió y el modelo no lo detectó.


##### Interpretabilidad global

Las más importantes son `Humidity3pm` (0,998), `Pressure3pm` (0,926), `Pressure9am` (0,597) y `WindGustSpeed` (0,581). Las menos, `WindDir9am_sin` (0,008) y `WindGustDir_sin` (0,019): la dirección del viento pesa poco.

**Celda 133**

```python
# Valores SHAP de todo test con los datos de entrada, y gráfico de barras con la importancia media de las 23 variables
explicacion_global = shap.Explanation(values=shap_values, base_values=explainer.expected_value,
                                      data=X_test_esc, feature_names=feature_names)
shap.plots.bar(explicacion_global, max_display=23)
```

Gráfico de barras (explicación global) con la importancia media de las 23 variables. Se arma un `shap.Explanation` con los valores SHAP de todo test y `shap.plots.bar` muestra el promedio del valor absoluto del aporte de cada variable.

**Celda 135**

```python
# Beeswarm: dirección en la que empuja cada variable y cómo se relaciona con su valor
shap.plots.beeswarm(explicacion_global, max_display=23)
```

Beeswarm: un punto por cada día de test y variable. La posición horizontal es cuánto empujó la variable hacia lluvia (derecha) o hacia no lluvia (izquierda) y el color es el valor de la variable ese día (rojo alto, azul bajo). Muestra la dirección del efecto, algo que el gráfico de barras no muestra.

**Celda 137**

```python
# Importancia de cada variable: promedio del valor absoluto del SHAP en test, de mayor a menor
importancia = pd.Series(np.abs(shap_values).mean(axis=0), index=feature_names).sort_values(ascending=False)
importancia.round(3)
```

Ranking numérico de la importancia: `np.abs(shap_values).mean(axis=0)` promedia el valor absoluto de los aportes de cada variable sobre todos los días de test (`axis=0` promedia por columna). Se le ponen los nombres con `pd.Series(..., index=feature_names)` y `sort_values(ascending=False)` ordena. Las cuatro primeras son `Humidity3pm` (0,998), `Pressure3pm` (0,926), `Pressure9am` (0,597) y `WindGustSpeed` (0,581).

Salida guardada:

```text
Humidity3pm        0.998
Pressure3pm        0.926
Pressure9am        0.597
WindGustSpeed      0.581
MinTemp            0.285
Mes_cos            0.211
Latitud            0.186
RainToday          0.180
WindSpeed3pm       0.178
Mes_sin            0.135
Humidity9am        0.122
Temp9am            0.118
WindDir3pm_cos     0.113
WindDir3pm_sin     0.098
MaxTemp            0.071
WindGustDir_cos    0.061
Longitud           0.061
WindDir9am_cos     0.058
Rainfall           0.056
WindSpeed9am       0.039
Temp3pm            0.021
WindGustDir_sin    0.019
WindDir9am_sin     0.008
dtype: float64
```


#### Ítem 6: AutoML con PyCaret

PyCaret entrena una lista de modelos con validación cruzada dentro de train y los ordena por AUC. Gana CatBoost (AUC 0,8960); la regresión logística queda quinta (0,8585). En test, CatBoost da AUC 0,887 y F1 0,646 con umbral 0,5.

**Celda 139**

```python
# Experimento de PyCaret con las 23 columnas de train más RainTomorrow como objetivo
from pycaret.tasks import ClassificationExperiment

experimento = ClassificationExperiment(target='RainTomorrow', session_id=42).fit(X_train_esc.assign(RainTomorrow=y_train))
```

Crea el experimento de PyCaret, una librería de AutoML (automatiza la prueba de modelos).

- `ClassificationExperiment(target='RainTomorrow', session_id=42)` declara que es un problema de clasificación, cuál es la columna objetivo y la semilla (`session_id`).
- `.fit(...)` recibe la tabla de train con las 23 columnas más `RainTomorrow`: `X_train_esc.assign(RainTomorrow=y_train)` agrega el target como una columna más. PyCaret no ve validación ni test.


##### Comparación de modelos

**Celda 141**

```python
# Entrena los modelos de PyCaret con validación cruzada, los ordena por AUC y se queda con el mejor
import time

inicio = time.time()
resultado = experimento.compare_models(sort='AUC')
mejor_modelo = resultado.best
print(f'Tardó {(time.time() - inicio) / 60:.1f} minutos')
resultado.leaderboard
```

Entrena y compara los modelos de PyCaret.

- `compare_models(sort='AUC')` entrena cada modelo de clasificación con validación cruzada dentro de train y los ordena por AUC (el orden por defecto sería el accuracy).
- `resultado.best` es el mejor modelo (CatBoost) y `resultado.leaderboard` la tabla con las métricas promedio de la validación cruzada.
- `time.time()` antes y después mide cuánto tardó: 3,2 minutos.
- En la tabla, `svm` y `ridge` figuran con AUC 0 porque no devuelven probabilidades y PyCaret no puede calcularlo.

Salida guardada:

```text
Tardó 3.2 minutos
       Model  Accuracy     AUC  Recall   Prec.      F1   Kappa     MCC
0   catboost    0.8636  0.8960  0.5606  0.7720  0.6495  0.5675  0.5787
1         et    0.8558  0.8872  0.4951  0.7861  0.6074  0.5246  0.5457
2         rf    0.8562  0.8853  0.5115  0.7742  0.6159  0.5319  0.5493
3        gbc    0.8515  0.8727  0.5012  0.7580  0.6034  0.5167  0.5334
4         lr    0.8423  0.8585  0.4904  0.7209  0.5836  0.4907  0.5046
5        lda    0.8418  0.8569  0.5041  0.7101  0.5895  0.4950  0.5062
6        ada    0.8379  0.8478  0.4813  0.7062  0.5723  0.4767  0.4901
7        qda    0.8266  0.8466  0.5428  0.6351  0.5853  0.4765  0.4789
8        knn    0.8405  0.8284  0.4896  0.7134  0.5806  0.4863  0.4995
9         nb    0.8071  0.8188  0.5275  0.5794  0.5521  0.4296  0.4304
10        dt    0.7873  0.7025  0.5480  0.5275  0.5375  0.3994  0.3996
11     dummy    0.7745  0.5000  0.0000  0.0000  0.0000  0.0000  0.0000
12       svm    0.8389  0.0000  0.4683  0.7207  0.5665  0.4732  0.4904
13     ridge    0.8396  0.0000  0.4362  0.7474  0.5507  0.4613  0.4861
```


##### El mejor modelo en test

**Celda 144**

```python
# Métricas en test del mejor modelo de PyCaret junto a los modelos anteriores y al modelo base, todos con umbral 0.5
prob_automl = mejor_modelo.predict_proba(X_test_esc)[:, 1]
tabla_automl = pd.DataFrame({
    'AutoML': metricas(y_test, prob_automl),
    'Optimizado': metricas(y_test, prob_opt['Test']),
    'Balanceado': metricas(y_test, prob['Balanceado']['Test']),
    'Sin balancear': metricas(y_test, prob['Sin balancear']['Test']),
    'Modelo base': metricas(y_test, ingenuo['Test'])}).T
tabla_automl.round(3)
```

Mide el mejor modelo de PyCaret en test y lo pone en la misma tabla que los anteriores, todos con umbral 0,5. `mejor_modelo.predict_proba(X_test_esc)[:, 1]` da la probabilidad de lluvia en test, y `metricas(...)` calcula las métricas con la función del ítem 2. `.T` pone cada modelo en una fila. CatBoost da AUC 0,887 y la regresión logística balanceada 0,851.

Salida guardada:

```text
               Accuracy  Precision  Recall  Especificidad     F1    AUC
AutoML            0.853      0.752   0.566          0.942  0.646  0.887
Optimizado        0.772      0.513   0.765          0.774  0.614  0.850
Balanceado        0.772      0.513   0.765          0.774  0.614  0.851
Sin balancear     0.832      0.711   0.491          0.938  0.581  0.850
Modelo base       0.741      0.453   0.449          0.832  0.451  0.640
```


##### Qué observamos


#### Ítem 7: redes neuronales

Red densa con ReLU en las capas ocultas y una neurona de salida con sigmoide; la pérdida es la entropía cruzada binaria. No lleva pesos por clase, así que el umbral se elige en validación.

**Celda 147**

```python
# Red densa: capas ocultas con ReLU y dropout, salida sigmoide y entropía cruzada binaria; semilla fija para que los resultados se repitan
import tensorflow as tf

tf.keras.utils.set_random_seed(42)
tf.config.experimental.enable_op_determinism()

def armar_red(neuronas, dropout, learning_rate):
    red = tf.keras.models.Sequential()
    for n in neuronas:
        red.add(tf.keras.layers.Dense(n, activation='relu'))
        red.add(tf.keras.layers.Dropout(dropout))
    red.add(tf.keras.layers.Dense(1, activation='sigmoid'))
    red.compile(optimizer=tf.keras.optimizers.Adam(learning_rate=learning_rate), loss='binary_crossentropy')
    return red
```

Define cómo se arma una red neuronal densa y fija la semilla.

- `tf.keras.utils.set_random_seed(42)` fija el azar de Python, NumPy y TensorFlow, y `enable_op_determinism()` pide operaciones deterministas, así cada corrida da los mismos números.
- `armar_red(neuronas, dropout, learning_rate)` construye la red capa por capa. `Sequential()` es una pila de capas. Por cada valor de `neuronas` agrega una capa `Dense(n, activation='relu')` (n neuronas con activación ReLU, que deja pasar los valores positivos y pone cero a los negativos) y una `Dropout(dropout)` (apaga al azar esa proporción de salidas en cada paso de entrenamiento, para regularizar).
- La última capa, `Dense(1, activation='sigmoid')`, es una sola neurona cuya salida entre 0 y 1 es la probabilidad de lluvia, igual que en la regresión logística.
- `compile(optimizer=Adam(...), loss='binary_crossentropy')` define cómo aprende: Adam es una variante del descenso por gradiente que adapta el paso, con tamaño base `learning_rate`, y la pérdida es la entropía cruzada binaria.


##### Red base

Capas de 32 y 16 neuronas (1.313 parámetros), 30 épocas y lotes de 256. En test, con su umbral (0,176): AUC 0,879 y F1 0,627.

**Celda 149**

```python
# Red base: dos capas ocultas de 32 y 16 neuronas, sin dropout, 30 épocas midiendo la pérdida en validación
red_base = armar_red([32, 16], dropout=0, learning_rate=0.001)
historia = red_base.fit(X_train_esc, y_train, validation_data=(X_val_esc, y_val), epochs=30, batch_size=256, verbose=0)
print('Parámetros de la red:', red_base.count_params())
```

Entrena la red base: dos capas ocultas de 32 y 16 neuronas, sin dropout y con `learning_rate` de 0,001.

- `fit(X_train_esc, y_train, validation_data=(X_val_esc, y_val), epochs=30, batch_size=256, verbose=0)` entrena durante 30 épocas con lotes de 256 días (mini-batch, como en el TP1) y calcula la pérdida en validación después de cada época. `verbose=0` silencia el progreso.
- `historia` guarda la pérdida por época en `historia.history`.
- `count_params()` cuenta los parámetros de la red: (23·32 + 32) + (32·16 + 16) + (16·1 + 1) = 768 + 528 + 17 = 1.313, es decir, pesos más un sesgo por neurona en cada capa.

Salida guardada:

```text
Parámetros de la red: 1313
```

**Celda 150**

```python
# Pérdida de la red base en train y validación según la época
plt.figure(figsize=(8, 5))
plt.plot(historia.history['loss'], label='Train')
plt.plot(historia.history['val_loss'], label='Validación')
plt.xlabel('Época')
plt.ylabel('Entropía cruzada binaria')
plt.title('Red base: pérdida por época')
plt.legend()
plt.subplots_adjust(bottom=0.15)
plt.figtext(0.5, 0.01, 'Figura 17. Pérdida de la red base en train y validación según la época.', ha='center', fontsize=9, style='italic')
plt.show()
```

Gráfico (Figura 17) de la pérdida de la red base en train y validación según la época: `historia.history['loss']` y `['val_loss']` son las listas con la pérdida de cada época. Sirve para ver si sobreajusta: si la de train sigue bajando y la de validación se aplana o sube, la red empieza a memorizar.


##### Métricas y fitting

AUC de 0,896 en train, 0,879 en validación y 0,879 en test: ajusta mejor que la regresión logística y sin sobreajuste grave.

**Celda 153**

```python
# Probabilidad de lluvia de la red base en cada conjunto y umbral más cercano al (0, 1) de la curva ROC en validación
prob_red = {conjunto: red_base.predict(X, verbose=0).ravel() for conjunto, X in [('Train', X_train_esc), ('Validación', X_val_esc), ('Test', X_test_esc)]}
fpr, tpr, umbrales = roc_curve(y_val, prob_red['Validación'])
umbral_red = umbrales[np.argmin(np.sqrt(fpr ** 2 + (1 - tpr) ** 2))]
print(f'Umbral elegido en validación: {umbral_red:.3f}')
```

Calcula la probabilidad de lluvia de la red base en los tres conjuntos y elige su umbral.

- `red_base.predict(X, verbose=0).ravel()` devuelve la probabilidad de cada día (`ravel()` aplana la matriz de una columna en un vector). El diccionario por comprensión lo hace para train, validación y test.
- El umbral se busca en validación con el criterio de siempre: el punto de la curva ROC más cercano a (0, 1). Da 0,176.

Salida guardada:

```text
Umbral elegido en validación: 0.176
```

**Celda 154**

```python
# Red base en train, validación y test con el umbral elegido, para ver el fitting
pd.DataFrame({conjunto: metricas(reales[conjunto], prob_red[conjunto], umbral_red) for conjunto in reales}).T.round(3)
```

Tabla del fitting de la red base: las métricas en train, validación y test con el umbral elegido. `metricas(reales[conjunto], prob_red[conjunto], umbral_red)` se calcula para cada conjunto. El AUC es 0,896, 0,879 y 0,879, parecido en los tres: no hay un sobreajuste grave.

Salida guardada:

```text
            Accuracy  Precision  Recall  Especificidad     F1    AUC
Train          0.779      0.506   0.855          0.757  0.636  0.896
Validación     0.790      0.493   0.807          0.786  0.612  0.879
Test           0.764      0.502   0.836          0.741  0.627  0.879
```


##### Optimización de hiperparámetros

Optuna con 20 pruebas sobre capas, neuronas, dropout y learning_rate. La mejor: dos capas de 114 y 115 neuronas, dropout de 0,19 y learning_rate de 0,0024 (AUC 0,885 en validación). Los k-folds no corresponden y el grid search crece demasiado rápido.

**Celda 157**

```python
# Optuna: 20 pruebas que eligen capas, neuronas por capa, dropout y learning_rate; cada una entrena 10 épocas con train y devuelve el AUC de validación
def objetivo_red(trial):
    neuronas = [trial.suggest_int(f'neuronas_capa_{i}', 4, 128) for i in range(trial.suggest_int('capas', 1, 3))]
    red = armar_red(neuronas, trial.suggest_float('dropout', 0, 0.5), trial.suggest_float('learning_rate', 1e-4, 1e-2, log=True))
    red.fit(X_train_esc, y_train, epochs=10, batch_size=256, verbose=0)
    return roc_auc_score(y_val, red.predict(X_val_esc, verbose=0).ravel())

estudio_red = optuna.create_study(direction='maximize', sampler=optuna.samplers.TPESampler(seed=42))
estudio_red.optimize(objetivo_red, n_trials=20)
print('Mejor combinación:', estudio_red.best_params)
print(f'AUC en validación: {estudio_red.best_value:.5f}')
```

Optuna aplicado a la red: 20 pruebas que eligen la arquitectura y el aprendizaje.

- `objetivo_red(trial)` propone la cantidad de capas (`suggest_int('capas', 1, 3)`), las neuronas de cada una (`suggest_int(..., 4, 128)`), el dropout (de 0 a 0,5) y el `learning_rate` (`log=True` lo busca en escala logarítmica entre 0,0001 y 0,01). Arma la red con `armar_red`, la entrena 10 épocas con train y devuelve el AUC en validación.
- `TPESampler(seed=42)` fija el azar de Optuna y `optimize(..., n_trials=20)` hace 20 ensayos.
- La mejor combinación tiene dos capas de 114 y 115 neuronas, dropout de 0,19 y `learning_rate` de 0,0024, con un AUC de 0,885 en validación.

Salida guardada:

```text
[I 2026-11-16 19:30:26,864] A new study created in memory with name: no-name-0d7a1332-6ddc-4584-9776-3edc102a6e27
Mejor combinación: {'capas': 2, 'neuronas_capa_0': 114, 'neuronas_capa_1': 115, 'dropout': 0.19198497944713622, 'learning_rate': 0.0024430964076656964}
AUC en validación: 0.88525
```


##### Red optimizada

En test, con su umbral (0,206): AUC 0,882 y F1 0,637. Optimizar sumó 0,003 de AUC; la mejora grande vino de pasar a un modelo no lineal.

**Celda 160**

```python
# Red con la mejor combinación de Optuna, entrenada 10 épocas como en la búsqueda, y su umbral buscado en validación
mejor = estudio_red.best_params
red_opt = armar_red([mejor[f'neuronas_capa_{i}'] for i in range(mejor['capas'])], mejor['dropout'], mejor['learning_rate'])
red_opt.fit(X_train_esc, y_train, epochs=10, batch_size=256, verbose=0)
prob_red_opt = {conjunto: red_opt.predict(X, verbose=0).ravel() for conjunto, X in [('Train', X_train_esc), ('Validación', X_val_esc), ('Test', X_test_esc)]}
fpr, tpr, umbrales = roc_curve(y_val, prob_red_opt['Validación'])
umbral_red_opt = umbrales[np.argmin(np.sqrt(fpr ** 2 + (1 - tpr) ** 2))]
print(f'Umbral elegido en validación: {umbral_red_opt:.3f}')
```

Entrena la red optimizada y busca su umbral. `mejor = estudio_red.best_params` es el diccionario con la mejor combinación, y la lista por comprensión `[mejor[f'neuronas_capa_{i}'] for i in range(mejor['capas'])]` arma las neuronas de cada capa a partir de él. Se entrena 10 épocas con train, se calculan las probabilidades en los tres conjuntos y el umbral en validación, con el punto más cercano a (0, 1): 0,206.

Salida guardada:

```text
Umbral elegido en validación: 0.206
```

**Celda 161**

```python
# Métricas en test de las dos redes, la regresión logística balanceada y el modelo base, con 0.5 y con el umbral elegido en validación
tabla_red = pd.DataFrame({
    'Red base (0.5)': metricas(y_test, prob_red['Test']),
    f'Red base ({umbral_red:.3f})': metricas(y_test, prob_red['Test'], umbral_red),
    'Red optimizada (0.5)': metricas(y_test, prob_red_opt['Test']),
    f'Red optimizada ({umbral_red_opt:.3f})': metricas(y_test, prob_red_opt['Test'], umbral_red_opt),
    'Logística balanceada (0.5)': metricas(y_test, prob['Balanceado']['Test']),
    f"Logística balanceada ({umbral_optimo['Balanceado']:.3f})": metricas(y_test, prob['Balanceado']['Test'], umbral_optimo['Balanceado']),
    'Modelo base': metricas(y_test, ingenuo['Test'])}).T
tabla_red.round(3)
```

Tabla en test de siete configuraciones, con umbral 0,5 y con el elegido en validación: red base, red optimizada, regresión logística balanceada y modelo base. La red optimizada da AUC 0,882 y F1 0,637 con su umbral; la regresión logística balanceada, 0,851 y 0,601.

Salida guardada:

```text
                              Accuracy  Precision  Recall  Especificidad  \
Red base (0.5)                   0.847      0.730   0.561          0.935
Red base (0.176)                 0.764      0.502   0.836          0.741
Red optimizada (0.5)             0.851      0.764   0.538          0.948
Red optimizada (0.206)           0.774      0.515   0.833          0.756
Logística balanceada (0.5)       0.772      0.513   0.765          0.774
Logística balanceada (0.458)     0.749      0.482   0.798          0.733
Modelo base                      0.741      0.453   0.449          0.832
                                 F1    AUC
Red base (0.5)                0.634  0.879
Red base (0.176)              0.627  0.879
Red optimizada (0.5)          0.631  0.882
Red optimizada (0.206)        0.637  0.882
Logística balanceada (0.5)    0.614  0.851
Logística balanceada (0.458)  0.601  0.851
Modelo base                   0.451  0.640
```


##### Explicabilidad con SHAP

Como la red no es lineal se usa `shap.Explainer` con la función de predicción, 100 días de referencia y 1.000 días de test; tarda unos 9 minutos. Los valores quedan en probabilidad y no en log-odds.

**Celda 164**

```python
# Explainer SHAP de la red optimizada con 100 días de train de referencia; explica los dos días del ítem 5 y 1000 días de test al azar
muestra = np.r_[acierto, error, np.random.default_rng(42).choice(len(X_test_esc), 1000, replace=False)]
explainer_red = shap.Explainer(lambda X: red_opt.predict(X, verbose=0).ravel(), X_train_esc.sample(100, random_state=42), feature_names=feature_names, seed=42)
shap_red = explainer_red(X_test_esc.iloc[muestra])
print('Valores SHAP:', shap_red.values.shape)
```

Prepara SHAP para la red optimizada.

- La red no es lineal, así que no sirve `LinearExplainer`. `shap.Explainer(funcion, referencia)` recibe una función que predice (`lambda X: red_opt.predict(X, verbose=0).ravel()`) y una muestra de referencia de 100 días de train (`X_train_esc.sample(100, random_state=42)`).
- `muestra` junta las posiciones de los dos días de Albury del ítem 5 (`acierto` y `error`) y 1.000 días de test elegidos al azar (`choice(..., replace=False)` no repite). `np.r_[...]` concatena los índices.
- `shap_red = explainer_red(X_test_esc.iloc[muestra])` calcula los valores SHAP de esos 1.002 días. Es lento (unos 9 minutos) porque estima cada valor reemplazando variables por valores de la referencia y midiendo cuánto cambia la predicción.
- Los valores quedan en probabilidad y no en log-odds.

Salida guardada:

```text
PermutationExplainer explainer: 1003it [09:45,  1.68it/s]
Valores SHAP: (1002, 23)
```


##### Interpretabilidad local

Los mismos dos días de Albury, ahora con la red: 0,759 en el acierto y 0,055 en el error.

**Celda 166**

```python
# Waterfall de la red para el día que la regresión logística acierta
shap.plots.waterfall(shap_red[0])
```

Waterfall de la red para el primer día de Albury (el que la regresión logística acertó). `shap_red[0]` es la explicación de ese día: muestra el valor base de la red (0,209) y cuánto suma o resta cada variable hasta llegar a la predicción de 0,759.

**Celda 168**

```python
# Waterfall de la red para el día que la regresión logística no detecta
shap.plots.waterfall(shap_red[1])
```

Waterfall de la red para el segundo día (el que la regresión logística no detectó): `shap_red[1]`. La red le da 0,055, así que tampoco lo detecta.


##### Interpretabilidad global

El ranking de la red coincide en las cinco primeras variables con el de la regresión logística, pero usa más las temperaturas y la longitud, y sus contribuciones cambian según el resto de las variables.

**Celda 171**

```python
# Importancia media de cada variable según la red, en los 1000 días de test
shap.plots.bar(shap_red[2:], max_display=23)
```

Gráfico de barras con la importancia media de cada variable según la red. `shap_red[2:]` descarta los dos primeros (los días de Albury) y se queda con los 1.000 días al azar, para que el promedio no incluya esos dos casos elegidos a mano.

**Celda 172**

```python
# Beeswarm de la red en los 1000 días de test
shap.plots.beeswarm(shap_red[2:], max_display=23)
```

Beeswarm de la red en los 1.000 días de test. Muestra la dirección en que empuja cada variable. Si los puntos de una variable se dispersan para un mismo color, su efecto depende de las otras variables, algo que la regresión logística no puede hacer.

**Celda 174**

```python
# Ranking de importancia de la red contra el de la regresión logística (las escalas son distintas, por eso comparamos el puesto)
importancia_red = pd.Series(np.abs(shap_red[2:].values).mean(axis=0), index=feature_names).sort_values(ascending=False)
pd.DataFrame({'Importancia red': importancia_red.round(4),
              'Puesto red': range(1, len(importancia_red) + 1),
              'Puesto logística': importancia.rank(ascending=False).astype(int)[importancia_red.index]})
```

Compara el ranking de importancia de la red con el de la regresión logística. `np.abs(shap_red[2:].values).mean(axis=0)` promedia el valor absoluto del aporte de cada variable sobre los 1.000 días. `importancia.rank(ascending=False).astype(int)[importancia_red.index]` toma el puesto de cada variable en el ranking de la regresión logística (celda 137), en el mismo orden. Se comparan puestos y no valores porque las escalas son distintas (probabilidad contra log-odds).

Salida guardada:

```text
                 Importancia red  Puesto red  Puesto logística
Humidity3pm               0.1086           1                 1
Pressure3pm               0.0988           2                 2
WindGustSpeed             0.0576           3                 4
Pressure9am               0.0519           4                 3
MinTemp                   0.0375           5                 5
MaxTemp                   0.0364           6                15
Temp3pm                   0.0360           7                21
Temp9am                   0.0307           8                12
Longitud                  0.0305           9                17
Latitud                   0.0166          10                 7
WindDir3pm_cos            0.0143          11                13
Humidity9am               0.0140          12                11
WindSpeed3pm              0.0116          13                 9
Mes_cos                   0.0111          14                 6
WindDir9am_cos            0.0111          15                18
Mes_sin                   0.0106          16                10
Rainfall                  0.0092          17                19
WindSpeed9am              0.0086          18                20
WindGustDir_sin           0.0084          19                22
WindGustDir_cos           0.0075          20                16
WindDir3pm_sin            0.0073          21                14
WindDir9am_sin            0.0065          22                23
RainToday                 0.0055          23                 8
```


### Glosario de funciones

| Función o argumento | Qué hace |
|---|---|
| `fit(X)` | El objeto **aprende** parámetros de los datos (media y desvío, coeficientes, parámetros de un ARIMA). No devuelve datos transformados. |
| `transform(X)` | Aplica lo ya aprendido a datos nuevos. No recalcula nada. |
| `fit_transform(X)` | `fit` y `transform` sobre los mismos datos, en un solo paso. Se usa solo sobre train. |
| `predict_proba(X)` | Probabilidad de cada clase. `[:, 1]` toma la de la clase positiva (llueve). |
| `predict(X)` | En scikit-learn, la clase predicha con umbral 0,5. El notebook calcula la clase a mano con `probabilidad >= umbral` para poder cambiar el umbral. En Keras, `predict` devuelve la probabilidad. |
| `train.copy()` | Duplica la tabla para que modificar una copia no altere el original. |
| `isnull()` / `dropna()` | Marca los nulos (True/False) / elimina filas con nulos. `subset=` limita a ciertas columnas. |
| `groupby(col)` | Agrupa las filas por valor de una columna para calcular algo (mediana, moda, media) por grupo. |
| `reindex(...)` | Reordena o repite filas según una lista de claves. Se usa para pegar a cada día el valor de su ciudad. |
| `fillna(...)` | Reemplaza nulos con un valor o con otra tabla alineada por índice. |
| `value_counts()` | Cuenta cuántas veces aparece cada valor. |
| `quantile(q)` | Valor por debajo del cual queda la fracción `q` de los datos (también sirve con fechas). |
| `astype(int)` | Convierte True/False a 1/0. |
| `random_state`, `seed` | Semilla del azar: con el mismo valor, el resultado se repite. |
| `class_weight="balanced"` | Pondera cada error según la frecuencia de su clase: los errores sobre la clase minoritaria pesan más. |
| `C` y `l1_ratio` | `C` es la inversa de la fuerza de la regularización (más chico, más castigo). `l1_ratio` mezcla los castigos: 0 es L2, 1 es L1 y los valores del medio son ElasticNet. |
| `confusion_matrix` | Tabla 2×2 con verdaderos negativos, falsos positivos, falsos negativos y verdaderos positivos, en ese orden al aplanarla. |
| `roc_curve` | Devuelve tasa de falsos positivos, de verdaderos positivos y los umbrales de cada punto de la curva ROC. |
| `KFold` y `cross_val_score` | `KFold` divide los datos en k partes. `cross_val_score` entrena k veces dejando una parte afuera y devuelve la métrica de cada una. |
| `GridSearchCV` | Prueba todas las combinaciones de una grilla de hiperparámetros y mide cada una con el esquema de validación indicado en `cv`. |
| Optuna (`trial`, `study`) | Búsqueda de hiperparámetros que elige cada prueba según las anteriores. `trial.suggest_*` propone un valor y `study.optimize` repite la prueba n veces. `TPESampler(seed=...)` fija su azar. |
| `SARIMAX` / ARIMA(1,0,1) | Modelo de series de tiempo: un valor depende de su valor anterior (AR), del error de la predicción anterior (MA) y de variables externas, acá el seno y el coseno de la fecha. |
| SHAP: valor base y valor SHAP | El valor base es lo que el modelo predice en promedio; el valor SHAP de una variable es lo que suma o resta ese día. Valor base más todos los SHAP da la predicción. |
| `compare_models` (PyCaret) | Entrena muchos modelos de clasificación con validación cruzada y devuelve el mejor y una tabla de métricas. |
| `Dense`, `Dropout`, ReLU | `Dense` es una capa de neuronas conectadas con todas las de la capa anterior. ReLU es su activación: deja pasar los positivos y anula los negativos. `Dropout` apaga al azar una proporción de salidas en cada paso de entrenamiento. |
| Adam, época, lote | Adam es un optimizador tipo descenso por gradiente. Una época es una pasada completa por train y un lote (`batch_size`) es el grupo de días con el que se calcula cada actualización de los pesos. |
| `np.argmin` | Posición del mínimo de un arreglo. |

## Ejemplo Práctico / Analogía

Pensá la división de los datos como un examen. Train son las clases con sus ejercicios: de ahí se aprende. Validación es el simulacro, que sirve para decidir cómo estudiar (qué umbral, qué imputación, qué hiperparámetros). Test es el examen final: se rinde una sola vez y ahí se mide cuánto se aprendió. Hacer `fit` con validación o con test equivale a ver las preguntas del examen antes de rendirlo, y la nota deja de significar lo que parece. Cortar por fecha es estudiar con los exámenes de años anteriores para rendir el del año que viene, y no mezclar preguntas de todos los años.

El umbral funciona como la sensibilidad de una alarma de humo. Un umbral alto casi nunca suena sin motivo, pero deja pasar incendios chicos: pocas falsas alarmas y muchas lluvias que se escapan. Un umbral bajo detecta casi todo, pero suena por cualquier cosa: más lluvias detectadas y más falsas alarmas. En test, el sin balancear con umbral 0,5 detecta el 49,1 % de las lluvias (recall 0,491), y con 0,193 detecta el 80,3 % (recall 0,803), a costa de muchas más falsas alarmas.

## Errores Comunes y Confusiones Típicas

- **Confusión**: "Para escalar el test hay que usar `fit_transform` también."
- **Corrección**: Solo `transform`. `fit_transform` sobre test recalcula media y desvío con datos de test y filtra información al entrenamiento.

- **Confusión**: "Un accuracy alto significa un buen modelo."
- **Corrección**: Con 22,5 % de días con lluvia, decir siempre "no llueve" da 77,5 % sin aprender nada. El sin balancear tiene accuracy 0,832 pero detecta solo el 49,1 % de las lluvias; el balanceado tiene 0,772 y detecta el 76,5 %.

- **Confusión**: "El umbral 0,5 es el óptimo porque es el que usa scikit-learn."
- **Corrección**: Es un valor por defecto. El umbral depende de qué error cuesta más y se elige en validación: 0,193 para el sin balancear y 0,458 para el balanceado.

- **Confusión**: "`class_weight="balanced"` hace que el modelo separe mejor las clases."
- **Corrección**: El AUC casi no cambia (0,850 contra 0,851). Balancear equivale a mover el umbral: con el umbral elegido en validación los dos modelos quedan parecidos.

- **Confusión**: "La validación cruzada k-folds siempre es mejor que un único corte."
- **Corrección**: Con datos en el tiempo, las partes al azar mezclan días futuros con el entrenamiento y dan una medida más optimista (AUC 0,8581 contra 0,8549 con el corte por fecha).

- **Confusión**: "Si una imputación reduce el error, el modelo mejora."
- **Corrección**: El ARIMA imputó mejor (error 0,635 contra 0,747) pero el AUC de la regresión logística fue prácticamente el mismo (0,85634 contra 0,85641). Un método de imputación se elige por su efecto en el modelo.

- **Confusión**: "Optimizar hiperparámetros mejora el modelo."
- **Corrección**: En la regresión logística no cambió nada (todas las combinaciones razonables dan AUC 0,85639). La mejora vino de cambiar de modelo: la red llegó a AUC 0,882 y CatBoost a 0,887, contra 0,851.

- **Confusión**: "Un valor SHAP bajo significa que la variable no sirve."
- **Corrección**: Significa que el modelo la usa poco, y con variables correlacionadas el peso se reparte entre ellas. SHAP tampoco prueba que una variable cause la lluvia.

## Autoevaluación Rápida

1. ¿Por qué el escalador se ajusta con train y a validación y test solo se les aplica `transform`?

<details><summary>Ver respuesta</summary>

Porque media y desvío son información que el modelo aprende, y validación y test deben comportarse como datos que todavía no existen. Si se hiciera `fit` también con ellos, el escalado usaría información del futuro (fuga de datos) y la métrica de test quedaría optimista. Lo mismo vale para las medianas de la imputación y para el modelo.

</details>

2. ¿Por qué se eliminó `RainfallTomorrow` y por qué se corta por fecha en lugar de al azar?

<details><summary>Ver respuesta</summary>

`RainTomorrow` es exactamente `RainfallTomorrow > 1`, así que esa columna contiene la respuesta y a las 23:59 no se conoce. El corte por fecha evita que el modelo aprenda de días posteriores a los que predice; además, el `RainToday` de un día es el `RainTomorrow` del anterior, y con un corte al azar train tendría la respuesta de días de test.

</details>

3. En test con umbral 0,5, el modelo sin balancear tiene accuracy 0,832 y el balanceado 0,772. ¿Cuál detecta mejor la lluvia y por qué el accuracy engaña?

<details><summary>Ver respuesta</summary>

El balanceado: recall 0,765 contra 0,491. El accuracy engaña porque el 77,5 % de los días es seco: un modelo que casi nunca predice lluvia acierta casi todos los días secos y tiene buen accuracy aunque se le escape la mitad de las lluvias. Hay que mirar recall, precisión y F1 de la clase "llueve".

</details>

4. ¿Cómo se eligió el umbral y por qué se hizo en validación y no en test?

<details><summary>Ver respuesta</summary>

Con la curva ROC de validación, tomando el punto más cercano a (0, 1), es decir el que minimiza la raíz de FPR² + (1 − TPR)². Da 0,193 para el sin balancear y 0,458 para el balanceado. El umbral es una decisión de armado del modelo; si se eligiera mirando test, ese conjunto dejaría de ser información nueva.

</details>

5. El ítem 4 no mejoró la regresión logística, pero la red y CatBoost sí lograron mejor AUC. ¿Qué indica eso?

<details><summary>Ver respuesta</summary>

Que el límite estaba en el propio modelo y no en los hiperparámetros: la regresión logística separa las clases con un hiperplano, y todas las combinaciones razonables de `C`, `l1_ratio` y `class_weight` dan AUC 0,85639. La red (AUC 0,882) y CatBoost (0,887) pueden armar fronteras no lineales y captan relaciones entre variables que la logística no representa.

</details>

## Para el Día del Examen

- `fit` solo con train; `transform` para validación y test; `fit_transform` solo sobre train. Lo mismo para medianas, modas, ARIMA y modelos.
- Corte por fecha 70/15/15 (99.293, 21.298 y 21.232 filas) y `RainfallTomorrow` eliminada por fuga de datos.
- Imputación: mediana por ciudad y mes con respaldo en ciudad y global. El ARIMA imputa mejor (0,635 contra 0,747) pero el AUC no cambia (0,85634 contra 0,85641).
- Regresión logística: sigmoide, probabilidad y umbral. Umbral en validación, punto más cercano a (0, 1): 0,193 sin balancear y 0,458 balanceado. `class_weight` equivale a mover el umbral y el AUC no cambia.
- Test, umbral 0,5: balanceada F1 0,614 y AUC 0,851; modelo base (mañana llueve si hoy llovió) F1 0,451 y AUC 0,640.
- k-folds al azar no corresponde con datos en el tiempo. Grid search (36) y Optuna (50) dan AUC 0,85639: optimizar no mejora la logística. La mejora viene del modelo: CatBoost AUC 0,887, red optimizada 0,882.
- SHAP: `Humidity3pm`, `Pressure3pm`, `Pressure9am` y `WindGustSpeed` son las más importantes, y la red coincide en el ranking. No prueba causalidad.
