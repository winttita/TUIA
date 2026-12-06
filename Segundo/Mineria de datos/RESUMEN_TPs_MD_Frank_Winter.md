# Minería de Datos — Resumen conceptual y de código de los TP1, TP2 y TP3

- Repositorio: <https://github.com/winttita/TP_MD_Frank_Winter>
- Materia: Minería de Datos (TUIA, UNR) — Año 2026
- Integrantes: Maximiliano Frank y Federico Winter

Este documento reúne el contenido de los tres notebooks. Cada sección incluye:

1. El enunciado resumido.
2. El concepto detrás de cada técnica.
3. El código del notebook, con su explicación.
4. Los resultados numéricos y la decisión tomada.

Los resultados salen de las salidas guardadas en los notebooks. No se re-ejecutó ningún código. Las figuras no se incluyen. Se describe lo que muestra cada una.

---

## Índice

1. [Panorama de los tres trabajos](#panorama)
2. [TP1 — Reducción de dimensionalidad y clustering (pingüinos)](#tp1)
3. [TP2 — Árboles, Bayes Ingenuo y k-NN](#tp2)
4. [TP3 — SVM y Random Forest (cultivos)](#tp3)
5. [Comparación entre los tres trabajos](#comparacion)

---

<a id="panorama"></a>
## 1. Panorama de los tres trabajos

| | TP1 | TP2 | TP3 |
|---|---|---|---|
| Unidades | 2 y 3 | 4 y 5 | 5 y 6 |
| Tipo de problema | No supervisado (visualización y clustering) | Regresión y clasificación | Clasificación multiclase |
| Dataset | `penguins_size.csv` (345 filas tras limpiar) | `1000_Companies.csv` (996) y `drugType.csv` (200) | `crop_recommendation_geo.csv` (49803) |
| Objetivo | `Especie` (3 clases) | `Profit` y `Droga` (5 clases) | `clase` (10 cultivos) |
| Técnicas | PCA, Isomap, t-SNE, K-means, jerárquico | Árbol regresor, árbol clasificador, Naive Bayes, k-NN | SVM lineal, SVM RBF, Random Forest |
| Semilla | 42 (elección propia) | 63 | 13 |
| Validación | Silhouette y GAP | Split 80/20 y 70/30 + CV de 5 folds en train | CV estratificada de 5 folds sobre todo el conjunto |

Notas sobre el repositorio:

- El `README.md` marca TP2 y TP3 como "pendiente". Está desactualizado. Los dos notebooks existen y están completos.
- El `README.md` nombra `dxCropRecommendation.csv`. El archivo real se llama `crop_recommendation_geo.csv`.
- El enunciado del TP3 dice `Clase` y `temp_mim_mensual`. El CSV usa `clase` y `temp_min_mensual`.
- Los enunciados piden informes sin teoría y con pocas figuras, cada una con su interpretación. Este documento agrega la teoría para estudiar.

---

<a id="tp1"></a>
## 2. TP1 — Reducción de dimensionalidad y clustering (Palmer Penguins)

### 2.1 Enunciado

Dataset: `penguins_size.csv`. Variable objetivo: `Especie`. El trabajo pide seis puntos:

1. EDA, limpieza, codificación y estandarización.
2. PCA con tres criterios para elegir componentes.
3. Isomap variando vecinos y componentes.
4. t-SNE variando iteraciones, componentes y perplejidad.
5. K-means con GAP y Silhouette, y un gráfico 3D.
6. Clustering jerárquico con GAP y Silhouette.

### 2.2 Idea central del trabajo

Las cuatro medidas morfológicas separan las especies. Las técnicas de reducción de dimensionalidad lo confirman. El clustering encuentra más estructura que las tres especies: separa también machos y hembras.

### 2.3 Librerías y carga

```python
import pandas as pd
import numpy as np
import warnings
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.manifold import Isomap, TSNE
from scipy.sparse.csgraph import connected_components

sns.set_theme(style="whitegrid")
pd.set_option('display.max_columns', None)
warnings.filterwarnings('ignore')
```

Explicación:

- `StandardScaler` estandariza las variables.
- `PCA`, `Isomap` y `TSNE` reducen dimensiones.
- `connected_components` cuenta componentes conexas del grafo de vecinos de Isomap.
- `warnings.filterwarnings` oculta avisos para limpiar la salida.

```python
df = pd.read_csv('./Data/penguins_size.csv', sep=';')

# El CSV termina cada fila con ';;', lo que genera columnas vacías 'Unnamed'
df = df.drop(columns=[c for c in df.columns if c.startswith('Unnamed')])
df.head()
```

Explicación:

- El CSV usa `;` como separador.
- Cada fila termina en `;;`. Eso crea columnas vacías `Unnamed`. El código las elimina.

Columnas del dataset: `Especie`, `Longitud Culmen (mm)`, `Profundidad Culmen (mm)`, `Longitud Aleta (mm)`, `Masa corporal (g)` y `Sexo`. El culmen es el pico del pingüino.

### 2.4 Punto 1 — Análisis exploratorio (EDA)

**Concepto.** El EDA responde cuatro preguntas antes de aplicar cualquier técnica:

1. ¿Cuál es la estructura? Filas, columnas, nulos y tipos.
2. ¿Cómo varía cada variable? Media, mediana, cuartiles y distribución.
3. ¿Cómo se relacionan las variables? Correlaciones.
4. ¿Qué hay que limpiar? Errores, nulos y atípicos.

#### Estructura

```python
df.shape[1], df.columns.tolist()   # (6, [...])
len(df)                            # 347
df.info()
```

Resultado: 347 filas y 6 columnas. Hay 2 nulos en cada medida numérica y 10 en `Sexo`.

```python
cat_columns = list(df.select_dtypes(include='object').columns)
num_columns = list(df.select_dtypes(include='number').columns)

for col in cat_columns:
    df[col] = df[col].astype('category')
```

Explicación:

- `cat_columns` guarda `Especie` y `Sexo`.
- `num_columns` guarda las cuatro medidas. El notebook reutiliza esta lista en todos los puntos.
- `astype('category')` evita que pandas trate esos campos como texto libre.

#### Estadísticas y categorías

```python
df.describe()

for col in cat_columns:
    print(f"Distribución de la columna '{col}':")
    print(df[col].value_counts(dropna=False))
```

Hallazgos:

| Variable | Media | Mediana | Rango |
|---|---|---|---|
| Longitud Culmen | 43.9 mm | 44.4 mm | 32.1 a 59.6 |
| Profundidad Culmen | 17.2 mm | 17.3 mm | 13.1 a 21.5 |
| Longitud Aleta | 201 mm | 197 mm | 172 a 231 |
| Masa corporal | 4204 g | 4050 g | 2700 a 6300 |

- `Especie` tiene 154 Adelie, 125 Gentoo y 68 Chinstrap. El desbalance es moderado.
- `Especie` tiene un error de escritura: "Adelie Penguin" con mayúscula y "Chinstrap penguin" con minúscula.
- `Sexo` tiene 10 nulos y un valor inválido `'.'`.
- La media de `Masa corporal` supera a la mediana en 150 g. Eso indica cola hacia valores altos.

#### Distribuciones y relaciones

```python
fig, axes = plt.subplots(2, 2, figsize=(12, 8))
for ax, col in zip(axes.ravel(), num_columns):
    sns.histplot(df[col], kde=True, ax=ax, color='steelblue')
    ax.set_title(col)

g = sns.pairplot(df, hue='Especie', palette='Set2', diag_kind='kde')
```

Explicación:

- El histograma con KDE muestra la forma de cada variable.
- El `pairplot` cruza todas las variables de a pares y colorea por especie.

Hallazgos:

- `Longitud Culmen` y `Longitud Aleta` tienen dos picos. Cada pico sugiere un subgrupo.
- Gentoo se distingue en aleta y masa: aletas más largas y más masa.
- En culmen se separan las tres: Adelie corto y profundo, Chinstrap largo y profundo, Gentoo largo y poco profundo.

#### Correlaciones

```python
corr = df[num_columns].corr()
sns.heatmap(corr, annot=True, fmt=".2f", cmap='coolwarm', vmin=-1, vmax=1)

sns.boxplot(data=df, x='Especie', y=col, hue='Especie', palette='Set2')
```

Hallazgos:

- `Longitud Aleta` y `Masa corporal`: correlación 0.87.
- `Profundidad Culmen` con `Longitud Aleta`: -0.58. Con `Masa corporal`: -0.47.
- `Longitud Culmen` con `Longitud Aleta`: 0.65.
- La correlación negativa de `Profundidad Culmen` viene de mezclar especies. Gentoo tiene culmen poco profundo y a la vez aletas largas. No es una relación dentro de una misma especie.
- Para una variable categórica como `Especie` conviene el boxplot, no un coeficiente.
- Gentoo se aísla en aleta, masa y profundidad. Solo `Longitud Culmen` separa a Adelie (mediana 38.8 mm) de Chinstrap (49.6 mm).

Expectativa: Gentoo será fácil de aislar. Adelie y Chinstrap costarán más.

### 2.5 Limpieza

#### Errores de carga

```python
# 1) Normalizamos el formato de 'Especie'
df['Especie'] = df['Especie'].astype(str).str.strip().str.title().astype('category')

# 2) El valor '.' en 'Sexo' es un error de carga -> lo tratamos como nulo
df['Sexo'] = df['Sexo'].astype(str).replace({'.': np.nan, 'nan': np.nan}).astype('category')
```

Explicación:

- `.str.title()` unifica las mayúsculas. Quedan tres especies bien escritas.
- El `'.'` pasa a `NaN`. Ahora `Sexo` tiene 11 nulos.

#### Nulos

```python
df.isna().sum()
print("Filas con al menos un nulo:", df.isna().any(axis=1).sum())   # 11
```

Hay dos casos:

1. Dos filas totalmente vacías. No aportan información. Se eliminan.
2. Nueve filas con solo `Sexo` nulo. Tienen las medidas completas. Se imputan.

```python
# 1) Eliminamos las filas completamente vacías
filas_vacias = df[num_columns].isna().all(axis=1)
df = df[~filas_vacias].copy()

# 2) Imputamos 'Sexo' con la moda por especie
df['Sexo'] = df.groupby('Especie', observed=True)['Sexo'].transform(
    lambda x: x.fillna(x.mode().iloc[0] if not x.mode().empty else np.nan))
```

Explicación:

- `.all(axis=1)` detecta filas con todas las medidas nulas.
- `groupby('Especie').transform(...)` calcula la moda de `Sexo` dentro de cada especie. Rellena los nulos con ese valor.
- Se usa la moda por especie porque la proporción de sexos puede variar entre especies.

Resultado: 345 filas, sin nulos. Se conserva el 99.4% de los datos.

#### Atípicos

```python
for col in num_columns:
    q1 = df[col].quantile(0.25)
    q3 = df[col].quantile(0.75)
    iqr = q3 - q1
    lower_bound = q1 - 1.5 * iqr
    upper_bound = q3 + 1.5 * iqr
    outliers = df[(df[col] < lower_bound) | (df[col] > upper_bound)]
```

**Concepto.** El criterio del IQR marca como atípico todo valor fuera de `[Q1 − 1.5·IQR, Q3 + 1.5·IQR]`.

Resultado: 0 atípicos en las cuatro variables. La dispersión global viene de mezclar tres especies. No hay nada que eliminar.

### 2.6 Codificación y estandarización

```python
especie_map = {'Adelie Penguin': 0, 'Chinstrap Penguin': 1, 'Gentoo Penguin': 2}
df['Especie_cod'] = df['Especie'].map(especie_map)
df['Sexo_cod'] = df['Sexo'].map({'MALE': 0, 'FEMALE': 1})
```

Explicación:

- `Especie_cod` es la versión numérica de la especie.
- `Sexo_cod` codifica `Sexo` como 0 y 1.
- Ninguna de las dos entra a los modelos. PCA, Isomap, t-SNE y el clustering usan solo las cuatro medidas.
- La especie sirve para colorear los gráficos y comparar con los clusters.

```python
# df queda en unidades originales para los gráficos; df_scaled se usa en los modelos
scaler = StandardScaler()
df_scaled = df.copy()
df_scaled[num_columns] = scaler.fit_transform(df[num_columns])
```

**Concepto.** `StandardScaler` aplica `z = (x − media) / desvío`. Cada variable queda con media 0 y desvío 1. Los métodos basados en distancias lo necesitan. Sin estandarizar, `Masa corporal` (en gramos) dominaría las distancias.

Resultado: media cercana a 0 y desvío 1.0014 en cada variable.

### 2.7 Punto 2 — PCA

**Concepto.** PCA busca nuevos ejes (componentes principales) que son combinaciones lineales de las variables. El primer eje captura la mayor varianza. Cada eje siguiente captura la mayor varianza restante y es perpendicular a los anteriores.

Se usan tres criterios para elegir cuántas componentes conservar:

| Criterio | Regla |
|---|---|
| Varianza acumulada | Conservar las componentes hasta pasar un umbral (75–80%). |
| Kaiser | Conservar las componentes con autovalor mayor que 1. |
| Codo | Conservar hasta el quiebre de la curva de varianza. |

```python
pca = PCA().set_output(transform="pandas")
df_pca = pca.fit_transform(df_scaled[num_columns])
df_pca[['Especie', 'Especie_cod']] = df_scaled[['Especie', 'Especie_cod']].values
```

Explicación:

- `PCA()` sin argumentos calcula las cuatro componentes.
- `set_output(transform="pandas")` devuelve un DataFrame con columnas `pca0` a `pca3`.
- Se agrega la especie para identificar cada punto en los gráficos.

#### Criterio 1: varianza acumulada

```python
var_exp = pca.explained_variance_ratio_
var_cum = np.cumsum(var_exp)

fig, ax = plt.subplots(figsize=(8, 5))
ax.bar(range(1, len(var_exp) + 1), var_exp, alpha=0.7, label='Varianza explicada')
ax.plot(range(1, len(var_exp) + 1), var_cum, color='red', marker='o', label='Varianza acumulada')
```

Resultado: PC1 explica 69.0%. PC2 explica 19.4%. Juntas acumulan 88.4%. PC3 agrega 9.0%. Con 2 componentes se supera el umbral de 75–80%.

#### Criterio 2: Kaiser

```python
eigenvalues = pca.explained_variance_
print("Autovalores:", np.round(eigenvalues, 3))
print("Componentes con autovalor > 1:", (eigenvalues > 1).sum())
```

Resultado: autovalores `[2.767, 0.777, 0.36, 0.107]`. Solo PC1 supera 1. Kaiser indica 1 componente.

#### Criterio 3: codo

```python
ax.plot(range(1, len(var_exp) + 1), var_exp, 'o-', linewidth=2, color='steelblue')
```

Resultado: la caída más fuerte es entre PC1 y PC2 (-0.50). Luego la curva se aplana (-0.10 y -0.06). El codo está en la componente 2.

#### Decisión

Los criterios no coinciden. Varianza acumulada y codo dicen 2. Kaiser dice 1.

El notebook elige la varianza acumulada. Con 2 componentes se conserva el 88.4%. Kaiser descarta PC2 por tener autovalor 0.78. Pero PC2 separa a Chinstrap de Adelie. Con una sola componente se perdería esa separación.

#### Visualización

```python
sns.scatterplot(data=df_pca, x='pca0', y='pca1', hue='Especie', palette='Set2', s=60)

# Cargas de cada variable y media de cada especie en las componentes
pd.DataFrame(pca.components_, columns=num_columns, index=['PC1', 'PC2', 'PC3', 'PC4']).round(2)
df_pca.groupby('Especie')[['pca0', 'pca1', 'pca2']].mean().round(2)
```

Cargas (cuánto pesa cada variable en la componente):

| | Long. Culmen | Prof. Culmen | Long. Aleta | Masa |
|---|---|---|---|---|
| PC1 | 0.46 | -0.40 | 0.58 | 0.55 |
| PC2 | 0.59 | 0.80 | 0.00 | 0.09 |

Media por especie:

| Especie | PC1 | PC2 | PC3 |
|---|---|---|---|
| Adelie | -1.46 | -0.12 | -0.30 |
| Chinstrap | -0.38 | 0.99 | 0.75 |
| Gentoo | 2.01 | -0.39 | -0.04 |

Interpretación:

- PC1 pesa en aleta (0.58) y masa (0.55). Es un eje de tamaño. Aísla a Gentoo.
- PC2 depende casi solo del culmen (0.80 y 0.59). Separa a Chinstrap de Adelie.
- PC3 no agrega separación relevante. Se confirma que alcanzan 2 componentes.
- El gráfico 3D (`ax.scatter` con `projection='3d'`) muestra las tres primeras componentes.

### 2.8 Punto 3 — Isomap

**Concepto.** Isomap es una técnica no lineal. Funciona en tres pasos:

1. Arma un grafo conectando cada punto con sus `n_neighbors` vecinos más cercanos.
2. Calcula la distancia geodésica entre todos los pares. Es el camino más corto por el grafo.
3. Proyecta a pocas dimensiones conservando esas distancias.

El error de reconstrucción mide cuánto se pierde al proyectar.

```python
resultados_isomap = {}
for k in [5, 15, 30, 50]:
    modelo = Isomap(n_neighbors=k, n_components=2)
    proyeccion = modelo.fit_transform(df_scaled[num_columns])
    resultados_isomap[k] = (modelo, proyeccion)
    n_conexas = connected_components(modelo.nbrs_.kneighbors_graph())[0]
    print(f"n_neighbors={k:2d} | error de reconstrucción: {modelo.reconstruction_error():.4f} | componentes conexas del grafo: {n_conexas}")
```

Explicación:

- Se prueban 4 valores de vecinos.
- Se guarda cada modelo y su proyección.
- `connected_components` cuenta cuántos bloques separados tiene el grafo.

| `n_neighbors` | Error de reconstrucción | Componentes conexas |
|---|---|---|
| 5 | 0.6671 | 2 |
| 15 | 0.4474 | 2 |
| 30 | 0.3759 | 2 |
| 50 | 0.3474 | 2 |

Interpretación:

- El error baja al subir los vecinos.
- El grafo queda en 2 bloques en los cuatro casos. Gentoo está tan lejos de Adelie y Chinstrap que ningún punto de un grupo es vecino del otro.
- Cuando el grafo no es conexo, sklearn lo completa con una arista de unión. Por eso Gentoo aparece como un segmento casi recto.
- Con 5 vecinos, Chinstrap forma una rama separada de Adelie. Con 30 y 50 se superponen.

#### Variar componentes

```python
# 3 componentes: se grafica cada par
pares = [(0, 1), (0, 2), (1, 2)]
proyeccion = Isomap(n_neighbors=k, n_components=3).fit_transform(df_scaled[num_columns])

# Error de reconstrucción para 1 a 4 componentes
for k in [5, 15, 30, 50]:
    for n in [1, 2, 3, 4]:
        modelo = Isomap(n_neighbors=k, n_components=n).fit(df_scaled[num_columns])
        print(modelo.reconstruction_error())
```

Con 15 vecinos, el error por componentes es: 1.021 (1), 0.447 (2), 0.288 (3), 0.235 (4). El codo está en 2.

#### Decisión

- `n_neighbors=15`. Conserva a Chinstrap como grupo reconocible sin tener el error más alto.
- `n_components=2`. Hay codo en el error. La tercera componente no mejora la separación. Coincide con PCA.
- Advertencia del notebook: el error entre distintos vecinos no es comparable. Cada valor arma un grafo distinto. La decisión se apoya sobre todo en los gráficos.

```python
isomap_final = Isomap(n_neighbors=15, n_components=2)
proyeccion_final = isomap_final.fit_transform(df_scaled[num_columns])
```

Resultado: Gentoo se separa sobre la Componente 1. Adelie y Chinstrap quedan parcialmente superpuestos.

### 2.9 Punto 4 — t-SNE

**Concepto.** t-SNE proyecta puntos a 2 o 3 dimensiones. Mantiene juntos a los puntos que son vecinos en el espacio original. Reglas de lectura:

- Solo importa qué puntos quedan juntos.
- La distancia entre grupos y su tamaño no significan nada.
- La perplejidad controla cuántos vecinos considera cada punto.
- `max_iter` es la cantidad de iteraciones de la optimización.
- La divergencia KL final mide el ajuste. No es comparable entre perplejidades distintas.

```python
resultados_tsne = {}
for perp in [10, 30, 50]:
    modelo = TSNE(n_components=2, perplexity=perp, max_iter=1000, init='pca', random_state=42)
    proyeccion = modelo.fit_transform(df_scaled[num_columns].to_numpy())
    resultados_tsne[perp] = (modelo, proyeccion)
    print(f"perplexity={perp:2d} | divergencia KL final: {modelo.kl_divergence_:.4f}")
```

Explicación:

- `init='pca'` y `random_state=42` hacen el resultado reproducible.
- KL final: 0.5511 (perplejidad 10), 0.3726 (30), 0.2524 (50). No sirve para elegir.

#### Perplejidad × iteraciones

```python
perplexities = [10, 30, 50]
iteraciones = [300, 500, 1000, 2000]

for perp in perplexities:
    for it in iteraciones:
        modelo = TSNE(n_components=2, perplexity=perp, max_iter=it, init='pca', random_state=42)
        proyeccion = modelo.fit_transform(df_scaled[num_columns].to_numpy())
```

Nota: sklearn exige `max_iter >= 250`. Las primeras 250 iteraciones son de exageración temprana.

Hallazgos:

- Perplejidad 10: Adelie y Gentoo se parten en subgrupos. Hay puntos sueltos.
- Perplejidad 30: tres grupos. Chinstrap forma un grupo aparte.
- Perplejidad 50: una cadena continua une a Chinstrap con Adelie.
- 300 iteraciones: no converge. KL más alta.
- 500 a 2000 iteraciones: casi no cambia. Con perplejidad 30 la KL es 0.380 (500), 0.373 (1000) y 0.369 (2000).

#### Variar componentes

```python
for n in [1, 2, 3]:
    modelo = TSNE(n_components=n, perplexity=30, max_iter=1000, init='pca', random_state=42)
    modelo.fit(df_scaled[num_columns].to_numpy())
```

KL: 0.545 (1), 0.373 (2), 0.273 (3). Se elige 2 porque la consigna pide un gráfico 2D.

#### Decisión

`perplexity=30`, `max_iter=1000`, `n_components=2`.

```python
tsne_final = TSNE(n_components=2, perplexity=30, max_iter=1000, init='pca', random_state=42)
proyeccion_tsne_final = tsne_final.fit_transform(df_scaled[num_columns].to_numpy())
```

Resultado: tres grupos compactos y bien diferenciados.

### 2.10 Punto 5 — K-means

**Concepto.** K-means agrupa los datos en `k` clusters:

1. Coloca `k` centroides.
2. Asigna cada punto al centroide más cercano.
3. Recalcula cada centroide como la media de sus puntos.
4. Repite hasta que no hay cambios.

La inercia es la suma de distancias cuadradas de cada punto a su centroide. Siempre baja al subir `k`. Por eso hacen falta criterios para elegir `k`.

Hipótesis inicial del notebook: `k=3`, uno por especie. También esperaban que `k=2` apareciera con fuerza.

```python
from sklearn.cluster import KMeans, AgglomerativeClustering
from sklearn.metrics import silhouette_score, silhouette_samples
from scipy.cluster.hierarchy import dendrogram, linkage

X_cluster = df_scaled[num_columns]
```

Explicación: se usan las mismas cuatro variables estandarizadas. Ni especie ni sexo entran al modelo.

#### Gráfico del codo

```python
Nc = range(1, 11)
kmeans = [KMeans(n_clusters=k, n_init=10, random_state=42).fit(X_cluster) for k in Nc]
inertias = [modelo.inertia_ for modelo in kmeans]
```

Resultado: la inercia cae de 1380 (k=1) a 569 (k=2) y a 386 (k=3). A partir de 5 se aplana. El codo no marca un único valor.

#### Estadístico GAP

**Concepto.** GAP compara la dispersión de tus datos con la de datos aleatorios sin estructura:

`Gap(k) = log(dispersión de referencia) − log(dispersión real)`

Un Gap alto indica que el agrupamiento real es mucho mejor que el azar. Dos reglas para elegir `k`:

- Máximo absoluto de Gap.
- Regla de Tibshirani: el menor `k` tal que `Gap(k) ≥ Gap(k+1) − s(k+1)`.

```python
def calculate_intra_cluster_dispersion(X, k):
    kmeans = KMeans(n_clusters=k, n_init=10, random_state=42)
    kmeans.fit(X)
    return kmeans.inertia_

gaps = []
sk = []
max_k = 10
np.random.seed(42)

for k in range(1, max_k + 1):
    real_inertia = calculate_intra_cluster_dispersion(X_cluster, k)
    inertia_list = []
    for _ in range(10):
        random_data = np.random.uniform(X_cluster.min(), X_cluster.max(), size=X_cluster.shape)
        inertia_list.append(calculate_intra_cluster_dispersion(random_data, k))
    reference_inertia = np.mean(inertia_list)
    gap = np.log(reference_inertia) - np.log(real_inertia)
    gaps.append(gap)
    sk.append(np.std(np.log(inertia_list)) * np.sqrt(1 + 1 / 10))

optimal_k = np.argmax(gaps) + 1
optimal_k_gap = next(k for k in range(1, max_k) if gaps[k - 1] >= gaps[k] - sk[k])
```

Explicación:

- Para cada `k` se calcula la inercia real.
- Se generan 10 conjuntos aleatorios uniformes dentro del rango de cada variable. Se usa el rango real porque los datos estandarizados no caen en [0, 1].
- `sk` es el desvío de las 10 réplicas, con corrección `sqrt(1 + 1/10)`.
- `optimal_k` es el máximo del Gap. `optimal_k_gap` aplica la regla de Tibshirani.

| k | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Gap | 0.516 | 1.140 | 1.355 | 1.439 | 1.559 | 1.575 | 1.580 | 1.571 | 1.564 | 1.540 |
| s(k) | 0.030 | 0.019 | 0.029 | 0.020 | 0.016 | 0.021 | 0.034 | 0.023 | 0.025 | 0.017 |

Resultado: el máximo cae en k=7. Pero supera a k=5 por 0.021, menos que el desvío (0.034). Con la regla de Tibshirani, el óptimo es **k=5**.

#### Coeficiente de Silhouette

**Concepto.** Para cada punto, Silhouette compara la distancia media a su propio cluster (`a`) con la distancia media al cluster vecino más cercano (`b`):

`s = (b − a) / max(a, b)`

Va de -1 a 1. Cerca de 1 indica un punto bien asignado. Se promedia sobre todos los puntos.

```python
def calculate_silhouette(X_scaled, k):
    kmeans = KMeans(n_clusters=k, n_init=10, random_state=42)
    kmeans.fit(X_scaled)
    labels = kmeans.labels_
    silhouette_avg = silhouette_score(X_scaled, labels)
    sample_silhouette_values = silhouette_samples(X_scaled, labels)
    return silhouette_avg, sample_silhouette_values

silhouette_scores = []
for k in range(2, max_k + 1):
    silhouette_avg, _ = calculate_silhouette(X_cluster, k)
    silhouette_scores.append(silhouette_avg)
optimal_k_sil = np.argmax(silhouette_scores) + 2
```

| k | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| Silhouette | 0.533 | 0.445 | 0.399 | 0.377 | 0.374 | 0.330 | 0.285 | 0.287 | 0.279 |

Resultado: el máximo está en **k=2** (0.533). Gentoo queda muy lejos de Adelie y Chinstrap.

#### Interpretación de los clusters

```python
for k in [2, 3, 5]:
    display(pd.crosstab(kmeans[k - 1].labels_, [df_scaled['Especie'], df_scaled['Sexo']],
                        rownames=[f'Cluster (k={k})']))
```

Explicación: `pd.crosstab` cruza los clusters con la especie y el sexo. Esas variables no se usaron para entrenar. Sirven para entender qué representa cada cluster.

- **k=2:** Gentoo de un lado. Adelie y Chinstrap juntos del otro.
- **k=3:** no recupera las especies. Un cluster mezcla 63 Chinstrap con 24 Adelie.
- **k=5:** Adelie se divide en un cluster de machos (58 M, 4 H) y otro de hembras (75 H, 14 M, 6 Chinstrap hembras). Gentoo se divide igual: machos (56 M, 2 H) y hembras (56 H, 10 M). Chinstrap queda en un cluster (62 de 68).

**Decisión: k=5.** Es el óptimo de GAP y tiene lectura clara: especie y, dentro de Adelie y Gentoo, tamaño por sexo. Silhouette prefiere 2 porque premia la separación de Gentoo. La hipótesis de k=3 no se cumplió.

#### Gráfico 3D

```python
kmeans_final = KMeans(n_clusters=5, n_init=10, random_state=42).fit(X_cluster)
df_kmeans = df[num_columns].copy()
df_kmeans['Cluster'] = kmeans_final.labels_

fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')
for cluster, color in zip(range(5), sns.color_palette('Set2', 5)):
    subset = df_kmeans[df_kmeans['Cluster'] == cluster]
    ax.scatter(subset['Longitud Culmen (mm)'], subset['Longitud Aleta (mm)'], subset['Masa corporal (g)'],
               label=f'Cluster {cluster}', color=color, s=40, alpha=0.8)
```

Explicación:

- El modelo se entrena con datos estandarizados. El gráfico usa `df` en unidades originales para leer los ejes en mm y g.
- Se eligen tres atributos: `Longitud Culmen`, `Longitud Aleta` y `Masa corporal`.
- `Profundidad Culmen` queda afuera porque solo separa a Gentoo. Aleta y masa ya lo hacen.

Perfil de los clusters (medianas):

| Cluster | Qué representa | Culmen (mm) | Aleta (mm) | Masa (g) |
|---|---|---|---|---|
| 0 | Adelie machos | 40.7 | 194 | 4088 |
| 1 | Gentoo machos | 49.8 | 222 | 5525 |
| 2 | Adelie hembras | 37.8 | 187 | 3400 |
| 3 | Gentoo hembras | 45.5 | 213 | 4713 |
| 4 | Chinstrap | 49.8 | 197 | 3763 |

### 2.11 Punto 6 — Clustering jerárquico

**Concepto.** El clustering aglomerativo empieza con cada punto como su propio cluster. En cada paso une los dos clusters más cercanos. El enlace de Ward une los clusters cuya fusión aumenta menos la varianza interna. El dendrograma muestra el árbol de uniones. La altura de cada unión es su costo. Un salto grande indica una fusión forzada, y por lo tanto un buen punto de corte.

```python
Z = linkage(X_cluster, 'ward')
dendrogram(Z, truncate_mode='lastp', p=20, show_leaf_counts=True, show_contracted=True)

for k in range(2, 9):
    print(f"de {k} a {k - 1} clusters: distancia de unión {Z[-(k - 1), 2]:.2f}")
```

Explicación:

- `linkage(..., 'ward')` construye el árbol.
- `truncate_mode='lastp', p=20` muestra solo las últimas 20 uniones.
- `Z[-(k-1), 2]` lee el costo de pasar de `k` a `k-1` clusters.

| Paso | Distancia de unión |
|---|---|
| 2 → 1 | 40.27 |
| 3 → 2 | 18.44 |
| 4 → 3 | 12.45 |
| 5 → 4 | 12.34 |
| 6 → 5 | 6.75 |

El salto más grande indica k=2. Los cortes en 3 y 5 también son posibles. Se decide con Silhouette y GAP.

#### Silhouette

```python
def calculate_silhouette(X_scaled, k, linkage='ward'):
    clustering = AgglomerativeClustering(n_clusters=k, linkage=linkage)
    labels = clustering.fit_predict(X_scaled)
    silhouette_avg = silhouette_score(X_scaled, labels)
    sample_silhouette_values = silhouette_samples(X_scaled, labels)
    return silhouette_avg, sample_silhouette_values
```

Resultado: máximo en k=2 (0.533). Luego 0.452 (k=3) y 0.361 (k=5). Igual que K-means.

#### GAP

```python
def calculate_intra_cluster_dispersion(X, k, linkage='ward'):
    clustering = AgglomerativeClustering(n_clusters=k, linkage=linkage)
    labels = clustering.fit_predict(X)
    X_np = X.to_numpy() if isinstance(X, pd.DataFrame) else X
    centroids = np.array([np.mean(X_np[labels == i], axis=0) for i in range(k)])
    return np.sum(np.linalg.norm(X_np - centroids[labels], axis=1)**2)
```

Explicación:

- `AgglomerativeClustering` no tiene `inertia_`. Por eso la función calcula los centroides a mano.
- Suma las distancias cuadradas de cada punto a su centroide.
- El resto del cálculo de Gap es idéntico al de K-means.

Resultado: la curva sube hasta k=5 (1.623) y queda plana (1.62 a 1.63). El máximo cae en k=10 (1.633), solo 0.010 sobre k=5. Con la regla de Tibshirani el óptimo es **k=5**.

#### Modelo final

```python
jerarquico_final = AgglomerativeClustering(n_clusters=5, linkage='ward').fit_predict(X_cluster)
display(pd.crosstab(jerarquico_final, [df_scaled['Especie'], df_scaled['Sexo']]))
display(pd.crosstab(jerarquico_final, kmeans_final.labels_))
```

Los cinco clusters reflejan especie y sexo:

- Gentoo machos: 63 M, 9 H.
- Gentoo hembras: 49 H, 3 M.
- Chinstrap: 57 de 68.
- Adelie machos: 53 M, 2 H y 3 Chinstrap.
- Adelie hembras: 77 H, 21 M y 8 Chinstrap hembras.

K-means y el jerárquico coinciden en 315 de 345 observaciones (91%).

### 2.12 Conclusiones del TP1

1. Gentoo es la especie más fácil de separar. Aparece aislada en PCA, Isomap, t-SNE, K-means y jerárquico. La causa principal son `Longitud Aleta` y `Masa corporal`.
2. Adelie y Chinstrap tienen tamaños parecidos. Se distinguen por la forma del culmen. PCA los separa en PC2. t-SNE con perplejidad 30 los separa mejor a simple vista.
3. PCA e Isomap cuentan la misma historia. Una técnica lineal ya alcanza para ver la estructura principal.
4. La hipótesis de 3 clusters no se confirmó. Silhouette eligió 2. GAP eligió 5.
5. El clustering encontró estructura más fina. Los clusters extra separan machos y hembras dentro de Adelie y Gentoo.
6. K-means y el jerárquico dan resultados muy parecidos (91% de coincidencia).
7. La especie explica la mayor parte de la variación. El sexo es una segunda fuente de variación.

---

<a id="tp2"></a>
## 3. TP2 — Árboles de decisión, Bayes Ingenuo y k-NN

### 3.1 Enunciado

El trabajo tiene dos partes. Todas las particiones y modelos usan `random_state=63`.

**Parte A — Regresión** (`1000_Companies.csv`, objetivo `Profit`):

1. Preparar datos. Generar particiones 80/20 y 70/30.
2. Ajustar un `DecisionTreeRegressor`. Explorar `max_depth`, `min_samples_leaf` y `min_samples_split`. Reportar MAE, MSE y RMSE.

**Parte B — Clasificación** (`drugType.csv`, objetivo `Droga`):

3. Preparar datos. Particiones estratificadas 80/20 y 70/30.
4. Árbol de clasificación con tuning y post-poda (`ccp_alpha`).
5. Naive Bayes, con discretización por cuantiles o `GaussianNB`.
6. k-NN con `n_neighbors` y `metric`.
7. Tabla comparativa y elección del mejor modelo.

Métricas de clasificación: Precision macro, Recall macro, Accuracy y matriz de confusión.

### 3.2 Idea central del trabajo

- En regresión, una sola variable (`RyD_Spend`) explica casi todo el `Profit`.
- En clasificación, un árbol de 6 hojas separa perfectamente las 5 drogas con reglas legibles.
- Con los mismos datos, Naive Bayes y k-NN rinden peor y no entregan reglas.

### 3.3 Librerías y funciones auxiliares

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from feature_engine.outliers import Winsorizer

from sklearn.model_selection import train_test_split, GridSearchCV, cross_val_score
from sklearn.compose import ColumnTransformer, make_column_transformer
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, OrdinalEncoder, StandardScaler, KBinsDiscretizer
from sklearn.tree import DecisionTreeRegressor, DecisionTreeClassifier, plot_tree
from sklearn.neighbors import KNeighborsClassifier
from sklearn.naive_bayes import GaussianNB, MultinomialNB
from sklearn.metrics import (mean_absolute_error, mean_squared_error, accuracy_score,
                             precision_score, recall_score, classification_report, ConfusionMatrixDisplay)

SEED = 63
```

Explicación:

- `Winsorizer` (de `feature-engine`) limita los valores extremos. En Colab hay que instalarlo con `!pip install feature-engine`.
- `GridSearchCV` prueba todas las combinaciones de una grilla con validación cruzada.
- `ColumnTransformer` aplica un transformador distinto a cada grupo de columnas.
- `SEED = 63` fija la semilla de todo el trabajo.

```python
def numerar(n):
    plt.tight_layout(rect=(0, 0.04, 1, 1))
    plt.figtext(0.5, 0.01, f"Figura {n}", ha="center", va="bottom")

def plot_correlation_heatmap(corr, title, n):
    ax = sns.heatmap(corr, vmin=-1, vmax=1, center=0,
                     cmap=sns.diverging_palette(20, 220, n=200),
                     square=True, annot=True, annot_kws={'size': 8})
    ax.set_xticklabels(ax.get_xticklabels(), rotation=45, horizontalalignment='right')
    plt.title(title)
    numerar(n)
    plt.show()

def fila(particion, modelo, y, pred):
    return {"Partición": particion, "Modelo": modelo,
            "Precision macro": precision_score(y, pred, average="macro", zero_division=0),
            "Recall macro": recall_score(y, pred, average="macro", zero_division=0),
            "Accuracy": accuracy_score(y, pred)}

def plot_cms(preds, titulo, n):
    fig, axes = plt.subplots(1, len(preds), figsize=(5.5 * len(preds), 4.8))
    for ax, (nombre, pred) in zip(axes, preds.items()):
        ConfusionMatrixDisplay.from_predictions(part_B[nombre][3], pred, ax=ax, cmap="Blues", colorbar=False)
        ax.set_title(f"partición {nombre}")
    plt.suptitle(titulo)
    numerar(n)
    plt.show()
```

Explicación de cada función:

- `numerar(n)` escribe "Figura n" debajo del gráfico.
- `plot_correlation_heatmap` dibuja una matriz de correlación como mapa de calor.
- `fila` arma una fila de resultados con Precision macro, Recall macro y Accuracy. `zero_division=0` evita errores si una clase no recibe predicciones.
- `plot_cms` dibuja una matriz de confusión por partición.

---

## Parte A — Regresión (`1000_Companies.csv`)

### 3.4 Variables

El conjunto tiene 1000 filas y 5 columnas.

| Variable | Qué representa | Tipo | Rol |
|---|---|---|---|
| `RyD_Spend` | Gasto en investigación y desarrollo | Continua | Predictora |
| `Administration` | Gasto en administración | Continua | Predictora |
| `MarketingSpend` | Gasto en marketing | Continua | Predictora |
| `State` | Estado (California, Florida, New York) | Categórica nominal | Predictora |
| `Profit` | Beneficio | Continua | Objetivo |

### 3.5 Actividad 1 — Preparación de datos

**Orden del flujo:** EDA con el conjunto completo, limpieza, split en train y test. El codificador y el estandarizador se ajustan solo con train. Así se evita la **fuga de datos** (que el test influya en el preprocesamiento).

```python
df = pd.read_csv("1000_Companies.csv")
df.info()

print("Columnas con nulos:", df.isna().any().sum())
print("Filas duplicadas:", df.duplicated().sum())
display(df[df.duplicated(keep=False)])
print((df.select_dtypes("number") == 0).sum().to_string())
print(df["State"].value_counts().to_string())
df.describe()
```

Hallazgos:

- Sin nulos.
- 1 fila duplicada (filas 335 y 755).
- 2 ceros en `RyD_Spend` y 3 en `MarketingSpend`.
- `State` parejo: California 344, New York 334, Florida 322.
- El máximo de `Profit` (476485) está lejos de la mediana (117641).

Hipótesis previa: `Profit` crece con `RyD_Spend` y `MarketingSpend`. `Administration` pesa poco. `State` influye poco. `RyD_Spend` y `MarketingSpend` están correlacionadas.

#### Distribuciones y correlación

```python
num_cols = ["RyD_Spend", "Administration", "MarketingSpend", "Profit"]
fig, axes = plt.subplots(2, 2, figsize=(11, 7))
for col, ax in zip(num_cols, axes.flatten()):
    sns.histplot(data=df, x=col, kde=True, edgecolor="black", linewidth=0.5, ax=ax)

plot_correlation_heatmap(df[num_cols].corr(), "Correlación de Pearson (datos originales)", 2)
```

Correlación de Pearson con `Profit`: `RyD_Spend` 0.95, `MarketingSpend` 0.92, `Administration` 0.74. Entre `RyD_Spend` y `MarketingSpend`: 0.98.

La hipótesis se cumple, salvo `Administration`. Su correlación es moderada y no débil.

#### Atípicos

```python
for col in num_cols:
    q1, q3 = df[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    low, up = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    n = ((df[col] < low) | (df[col] > up)).sum()
    print(f"{col}: {n} atípicos ({n / len(df) * 100:.1f}%), límites [{low:.0f}, {up:.0f}]")
```

| Variable | Atípicos |
|---|---|
| `RyD_Spend` | 0 |
| `Administration` | 22 (2.2%) |
| `MarketingSpend` | 0 |
| `Profit` | 3 (0.3%) |

Antes de borrar, se revisa si esas filas siguen la relación del resto.

```python
q1, q3 = df["Profit"].quantile([0.25, 0.75])
anomalas = df[(df["Profit"] > q3 + 1.5 * (q3 - q1)) | (df["Profit"] < q1 - 1.5 * (q3 - q1))]
display(anomalas)

qa1, qa3 = df["Administration"].quantile([0.25, 0.75])
adm = df[((df["Administration"] > qa3 + 1.5 * (qa3 - qa1)) | (df["Administration"] < qa1 - 1.5 * (qa3 - qa1)))
         & ~df.index.isin(anomalas.index)]
```

Hallazgos:

- Las 3 filas de `Profit` atípico son las filas 997, 998 y 999. Tienen `Profit` de 413956, 333962 y 476485. El máximo del resto es 192262. No siguen la recta de `Profit` contra `RyD_Spend`.
- Los otros 19 atípicos de `Administration` están entre las primeras 50 filas. Tienen `Profit` entre 35673 y 191792. Sí siguen la relación.

Decisión:

| Elemento | Acción | Motivo |
|---|---|---|
| 3 filas anómalas | Eliminar | No siguen la relación del resto |
| 19 atípicos de `Administration` | Conservar | Su `Profit` es coherente |
| Ceros en `RyD_Spend` y `MarketingSpend` | Conservar | Son gastos posibles |
| 1 fila duplicada | Eliminar | Una copia en train y otra en test inflaría el test |

```python
df_clean = df.drop(index=anomalas.index).drop_duplicates()   # 1000 -> 996 filas
```

Efecto en la correlación con `Profit`:

| Variable | Original | Limpio |
|---|---|---|
| `RyD_Spend` | 0.945 | 0.999 |
| `MarketingSpend` | 0.917 | 0.981 |
| `Administration` | 0.742 | 0.745 |

#### Particiones

```python
X = df_clean.drop(columns="Profit")
y = df_clean["Profit"]
particiones = {}
for nombre, ts in [("80/20", 0.2), ("70/30", 0.3)]:
    particiones[nombre] = train_test_split(X, y, test_size=ts, random_state=SEED)
```

| Partición | Train | Test |
|---|---|---|
| 80/20 | 796 | 200 |
| 70/30 | 697 | 299 |

#### Codificación y estandarización

```python
num_X = ["RyD_Spend", "Administration", "MarketingSpend"]
# State va primero: RyD_Spend y MarketingSpend casi empatan como corte
prep = ColumnTransformer([("cat", OneHotEncoder(sparse_output=False), ["State"]),
                          ("num", StandardScaler(), num_X)],
                         verbose_feature_names_out=False).set_output(transform="pandas")

datos = {}
for nombre, (Xtrn, Xtst, ytrn, ytst) in particiones.items():
    datos[nombre] = (prep.fit_transform(Xtrn), prep.transform(Xtst))   # fit solo con train
```

Explicación:

- `OneHotEncoder` convierte `State` en tres columnas 0/1. Un código 0, 1, 2 impondría un orden que no existe.
- `StandardScaler` estandariza las tres variables numéricas. Un árbol no lo necesita, pero la consigna lo pide.
- `fit_transform` en train y solo `transform` en test. Esto evita la fuga de datos.
- `Profit` es el objetivo y no se transforma.
- Consecuencia: los umbrales de los árboles quedan en unidades estandarizadas.

### 3.6 Actividad 2 — Árboles de decisión para regresión

**Concepto.** Un árbol de regresión divide el espacio de variables en regiones rectangulares. En cada hoja predice la media del objetivo de las filas que cayeron ahí. Cada corte elige la variable y el umbral que más reducen el error cuadrático.

Hiperparámetros explorados:

| Parámetro | Efecto |
|---|---|
| `max_depth` | Profundidad máxima. Más profundo, más ajuste y más riesgo de sobreajuste. |
| `min_samples_leaf` | Mínimo de observaciones por hoja. Evita hojas con pocos casos. |
| `min_samples_split` | Mínimo de observaciones para dividir un nodo. |

Grilla: `max_depth` en {3, 5, 10}, `min_samples_split` en {2, 5, 10}, `min_samples_leaf` en {1, 5, 10}. Son 27 combinaciones. Se elige por validación cruzada de 5 folds sobre train con RMSE. El test no interviene en la elección.

```python
param_grid = {"max_depth": [3, 5, 10],
              "min_samples_split": [2, 5, 10],
              "min_samples_leaf": [1, 5, 10]}

grids_A = {}
for nombre in particiones:
    Xtrn, ytrn = datos[nombre][0], particiones[nombre][2]
    grids_A[nombre] = GridSearchCV(DecisionTreeRegressor(random_state=SEED), param_grid, cv=5,
                                   scoring="neg_root_mean_squared_error").fit(Xtrn, ytrn)
```

Explicación:

- `scoring="neg_root_mean_squared_error"`: sklearn maximiza el score. Por eso usa el RMSE con signo negativo.
- El código luego lo multiplica por -1 para mostrarlo como `RMSE (CV)`.

Resultado en ambas particiones: `max_depth=10`, `min_samples_leaf=5`, `min_samples_split=2`.

| Partición | RMSE de validación | Profundidad real | Hojas |
|---|---|---|---|
| 80/20 | 1824 | 8 | 130 |
| 70/30 | 2167 | 8 | 106 |

Interpretación:

- Con `min_samples_leaf=5`, un nodo necesita al menos 10 observaciones para dividirse. Por eso `min_samples_split` de 2, 5 y 10 dan el mismo árbol. Hay 3 configuraciones empatadas.
- `max_depth=3` subajusta. No aparece entre las mejores.
- `min_samples_leaf=1` ajusta al ruido (RMSE 2195 y 2373 en el 80/20). `min_samples_leaf=10` sube el error (2056 y 2305).

#### Métricas en test

```python
preds_A, filas = {}, {}
for nombre, g in grids_A.items():
    ytst = particiones[nombre][3]
    preds_A[nombre] = g.predict(datos[nombre][1])
    mse = mean_squared_error(ytst, preds_A[nombre])
    filas[nombre] = {"MAE": mean_absolute_error(ytst, preds_A[nombre]), "MSE": mse, "RMSE": np.sqrt(mse)}
tabla_A = pd.DataFrame(filas).T.rename_axis("Partición")
```

**Concepto de las métricas:**

- MAE: promedio del error absoluto. Está en las unidades de `Profit`.
- MSE: promedio del error al cuadrado. Penaliza más los errores grandes.
- RMSE: raíz del MSE. Vuelve a las unidades de `Profit`.

| Partición | MAE | MSE | RMSE |
|---|---|---|---|
| 80/20 | 1098.9 | 12 222 722.2 | 3496.1 |
| 70/30 | 942.6 | 8 579 615.4 | 2929.1 |

Interpretación:

- El MAE es cerca del 1% de la mediana de `Profit` (117641).
- El RMSE supera al MAE. Hay pocos errores grandes.
- Los test son distintos (200 y 299 filas). La diferencia entre particiones no prueba que una sea mejor.

#### Gráfico del árbol e importancias

```python
for i, (nombre, g) in enumerate(grids_A.items(), 1):
    plt.figure(figsize=(22, 9))
    plot_tree(g.best_estimator_, feature_names=list(datos[nombre][0].columns),
              filled=True, rounded=True, max_depth=3, fontsize=9)

for nombre, g in grids_A.items():
    pd.DataFrame({"features": datos[nombre][0].columns,
                  "importances": g.best_estimator_.feature_importances_}) \
      .sort_values(by="importances", ascending=False).round(4)
```

Explicación:

- `plot_tree(..., max_depth=3)` dibuja solo 3 niveles. El árbol completo tiene 130 y 106 hojas.
- `feature_importances_` mide cuánto reduce cada variable el error en todo el árbol.

Hallazgos:

- La raíz divide por `RyD_Spend` en 0.031 (80/20) y 0.045 (70/30). Eso equivale a 82150.5 y 82618 en unidades originales.
- Los dos niveles siguientes también dividen por `RyD_Spend`.
- `MarketingSpend` aparece en el cuarto nivel. `State` no aparece.

| Variable | Importancia 80/20 | Importancia 70/30 |
|---|---|---|
| `RyD_Spend` | 0.9892 | 0.9909 |
| `MarketingSpend` | 0.0096 | 0.0058 |
| `Administration` | 0.0012 | 0.0032 |
| `State_*` | 0.0000 | 0.0000 |

`RyD_Spend` y `MarketingSpend` están correlacionadas (0.98). El árbol usa una y casi ignora la otra.

#### Real contra predicho

```python
ax.scatter(ytst, preds_A[nombre], s=12)
ax.plot([ytst.min(), ytst.max()], [ytst.min(), ytst.max()], color="red")
```

Los puntos se alinean sobre la diagonal. Pocos puntos se separan. Esos son los errores grandes que suben el RMSE.

---

## Parte B — Clasificación (`drugType.csv`)

### 3.7 Variables

El conjunto tiene 200 filas (pacientes) y 6 columnas.

| Variable | Qué representa | Tipo | Rol |
|---|---|---|---|
| `Edad` | Edad en años | Numérica discreta | Predictora |
| `Sexo` | F o M | Categórica nominal | Predictora |
| `BP` | Presión arterial (Bajo, Normal, Alto) | Categórica ordinal | Predictora |
| `Colesterol` | Normal o Alto | Categórica ordinal | Predictora |
| `Na_a_K` | Relación sodio/potasio en sangre | Continua | Predictora |
| `Droga` | DrogaA, DrogaB, DrogaC, DrogaX o DrogaY | Categórica nominal | Objetivo |

### 3.8 Actividad 3 — Preparación de datos

Orden del flujo: inspección general, split estratificado, EDA solo con train (partición 80/20, 160 filas).

Hipótesis: `Na_a_K` separa mejor las clases. `BP` y `Colesterol` aportan reglas. `Sexo` no influye. Las clases no están parejas.

```python
dd = pd.read_csv("drugType.csv")
dd.info()
print("Columnas con nulos:", dd.isna().any().sum())    # 0
print("Filas duplicadas:", dd.duplicated().sum())      # 0
dd.describe()
```

#### Balance de clases

```python
cantidad = dd["Droga"].value_counts()
balance = pd.DataFrame({"Cantidad": cantidad, "Porcentaje": (cantidad / len(dd) * 100).round(1)})
print("Razón clase mayoritaria / minoritaria:", round(cantidad.max() / cantidad.min(), 2))
```

| Droga | Cantidad | Porcentaje |
|---|---|---|
| DrogaY | 91 | 45.5% |
| DrogaX | 54 | 27.0% |
| DrogaA | 23 | 11.5% |
| DrogaC | 16 | 8.0% |
| DrogaB | 16 | 8.0% |

La mayoritaria es 5.69 veces la minoritaria. Responder siempre DrogaY daría Accuracy de 0.455.

Consecuencias:

- Se estratifican las particiones.
- Se evalúa con Precision y Recall macro, además de Accuracy.
- Para elegir hiperparámetros se usa F1 macro.

**Concepto de macro.** El promedio macro calcula la métrica por clase y promedia sin ponderar. Cada clase pesa igual, aunque tenga pocos casos. Detecta fallas en las clases chicas.

#### Particiones estratificadas

```python
Xd = dd.drop(columns="Droga")
yd = dd["Droga"]
part_B = {}
for nombre, ts in [("80/20", 0.2), ("70/30", 0.3)]:
    part_B[nombre] = train_test_split(Xd, yd, test_size=ts, random_state=SEED, stratify=yd)

Xtrn, Xtst, ytrn, ytst = part_B["80/20"]
train = pd.concat([Xtrn, ytrn], axis=1)
```

Explicación: `stratify=yd` mantiene la proporción de cada clase en train y en test.

| Partición | Train | Test |
|---|---|---|
| 80/20 | 160 | 40 |
| 70/30 | 140 | 60 |

DrogaB queda con 13 casos en train y 3 en test (80/20). Con 3 casos, un error baja el Recall de esa clase a 0.67.

#### EDA con train

```python
ordenes = {"Sexo": ["F", "M"], "BP": ["Bajo", "Normal", "Alto"], "Colesterol": ["Normal", "Alto"]}

sns.boxplot(data=train, x="Droga", y=col, order=orden, hue="Droga", hue_order=orden, palette="Set2", legend=False)

print(train.groupby("Droga")[["Edad", "Na_a_K"]].agg(["min", "max"]).round(2))
print(pd.crosstab(train["BP"], train["Droga"]))
print(pd.crosstab(train["Colesterol"], train["Droga"]))
print(pd.crosstab(train["Sexo"], train["Droga"]))
```

Hallazgos:

| Droga | Edad (min–max) | Na_a_K (min–max) |
|---|---|---|
| DrogaA | 19–50 | 6.27–13.31 |
| DrogaB | 51–74 | 8.62–14.24 |
| DrogaC | 16–72 | 6.77–14.16 |
| DrogaX | 15–74 | 6.68–14.64 |
| DrogaY | 15–74 | 15.02–38.25 |

- `Na_a_K` separa DrogaY. Sus valores empiezan en 15.02. Las otras clases no pasan de 14.64.
- DrogaA y DrogaB aparecen solo con `BP` Alto.
- DrogaC aparece solo con `BP` Bajo y `Colesterol` Alto.
- DrogaX nunca aparece con `BP` Alto.
- `Edad` separa DrogaA (hasta 50) de DrogaB (desde 51). No estaba prevista.
- `Sexo` reparte cada clase de forma pareja.

#### Correlación entre predictoras

```python
cat_cols = ["Sexo", "BP", "Colesterol"]
categorias = [["F", "M"], ["Bajo", "Normal", "Alto"], ["Normal", "Alto"]]
dd_cod = Xtrn.copy()
dd_cod[cat_cols] = OrdinalEncoder(categories=categorias).fit_transform(dd_cod[cat_cols])
plot_correlation_heatmap(dd_cod.corr(method="spearman"), "Correlación de Spearman entre variables predictoras (train)", 11)
```

Explicación:

- `OrdinalEncoder` con `categories=` explícito respeta el orden natural (Bajo < Normal < Alto).
- Se usa la correlación de Spearman, porque sirve para variables ordinales.
- Ninguna correlación supera 0.17 en valor absoluto. Las predictoras son casi independientes. Eso favorece a Naive Bayes.

#### Atípicos y preparación de dos versiones

```python
for col in ["Edad", "Na_a_K"]:
    q1, q3 = train[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    mask = (train[col] < q1 - 1.5 * iqr) | (train[col] > q3 + 1.5 * iqr)
    print(f"{col}: {mask.sum()} atípicos ({mask.mean() * 100:.1f}%)")
```

`Edad` no tiene atípicos. `Na_a_K` tiene 6 (3.8%), todos de DrogaY. No son errores. No se eliminan.

Para GaussianNB y k-NN se winsorizan. El árbol usa los valores originales.

**Concepto.** Winsorizar limita cada valor extremo al límite del IQR. No elimina filas. Reduce el peso de los extremos en distancias y varianzas.

```python
# Versión para GaussianNB y k-NN: ordinal + winsorizar + estandarizar
prep_B = ColumnTransformer([("cat", OrdinalEncoder(categories=categorias), cat_cols),
                            ("num", make_pipeline(Winsorizer(capping_method="iqr", tail="both", fold=1.5), StandardScaler()),
                             ["Edad", "Na_a_K"])],
                           verbose_feature_names_out=False).set_output(transform="pandas")
datos_B = {}
for nombre, (Xtrn, Xtst, ytrn, ytst) in part_B.items():
    datos_B[nombre] = (prep_B.fit_transform(Xtrn), prep_B.transform(Xtst))

# Versión para el árbol: solo codificar categóricas, numéricas sin tocar
prep_arbol = ColumnTransformer([("cat", OrdinalEncoder(categories=categorias), cat_cols)],
                               remainder="passthrough", verbose_feature_names_out=False).set_output(transform="pandas")
datos_arbol = {}
for nombre, (Xtrn, Xtst, ytrn, ytst) in part_B.items():
    datos_arbol[nombre] = (prep_arbol.fit_transform(Xtrn), prep_arbol.transform(Xtst))
```

Resumen de las tres versiones de datos:

| Modelo | Datos usados |
|---|---|
| Árbol | Categóricas con `OrdinalEncoder`. `Edad` y `Na_a_K` originales. Los umbrales se leen directo. |
| GaussianNB y k-NN | Ordinal + winsorizar + estandarizar. |
| Naive Bayes discretizado | Datos originales. Los cuantiles casi no dependen de los extremos. |

### 3.9 Actividad 4 — Árboles de decisión para clasificación

**Concepto.** Un árbol de clasificación divide los datos con reglas `variable <= umbral`. Cada corte busca nodos más puros (de una sola clase). La hoja predice la clase mayoritaria.

**Concepto: post-poda por complejidad de costo.** El parámetro `ccp_alpha` penaliza la cantidad de hojas. Con `alpha` creciente se podan las ramas que mejoran poco el ajuste. `alpha=0` no poda nada.

Grilla: `max_depth` en {2, 3, 4, 5, None}, `min_samples_leaf` en {1, 2, 5}, `min_samples_split` en {2, 5, 10}. Son 45 combinaciones. Validación cruzada de 5 folds sobre train con F1 macro.

Hipótesis: la raíz usa `Na_a_K`. `BP` y `Colesterol` aparecen después. El árbol es chico.

```python
param_grid_B = {"max_depth": [2, 3, 4, 5, None],
                "min_samples_leaf": [1, 2, 5],
                "min_samples_split": [2, 5, 10]}
grid_arbol = {}
for nombre, (Xtrn, Xtst) in datos_arbol.items():
    ytrn = part_B[nombre][2]
    g = GridSearchCV(DecisionTreeClassifier(random_state=SEED), param_grid_B, cv=5, scoring="f1_macro").fit(Xtrn, ytrn)
    grid_arbol[nombre] = g
```

Resultado en ambas particiones: `max_depth=4`, `min_samples_leaf=1`, `min_samples_split=2`, con 6 hojas.

| Partición | F1 macro CV | Configuraciones empatadas |
|---|---|---|
| 80/20 | 0.977 | 27 de 45 |
| 70/30 | 0.965 | 27 de 45 |

Mejor F1 por profundidad (80/20): 0.517 (prof. 2), 0.788 (3), 0.977 (4, 5 y None). Se necesitan al menos 4 niveles para separar 5 clases.

GridSearchCV devuelve la primera del empate. Es además la de menos hojas.

#### Post-poda

```python
alpha_sel = {}
for nombre, (Xtrn, Xtst) in datos_arbol.items():
    ytrn = part_B[nombre][2]
    params = grid_arbol[nombre].best_params_
    alphas = DecisionTreeClassifier(random_state=SEED, **params).cost_complexity_pruning_path(Xtrn, ytrn).ccp_alphas
    filas = []
    for a in alphas:
        arbol = DecisionTreeClassifier(random_state=SEED, **params, ccp_alpha=a)
        f1_cv = cross_val_score(arbol, Xtrn, ytrn, cv=5, scoring="f1_macro").mean()
        filas.append({"ccp_alpha": a, "F1 macro CV": f1_cv, "hojas": arbol.fit(Xtrn, ytrn).get_n_leaves()})
    tabla = pd.DataFrame(filas)
    mejores = tabla[tabla["F1 macro CV"] == tabla["F1 macro CV"].max()]
    alpha_sel[nombre] = mejores["ccp_alpha"].max()   # en empate, el alpha más grande (árbol más simple)
```

Explicación:

- `cost_complexity_pruning_path` devuelve la secuencia de valores de `alpha` donde el árbol cambia.
- Para cada `alpha` se mide el F1 por validación cruzada.
- Se elige el `alpha` de mejor F1. En empate, el más grande.

| `ccp_alpha` | F1 CV (80/20) | Hojas |
|---|---|---|
| 0.0000 | 0.9770 | 6 |
| 0.0624 | 0.8393 | 4 |
| 0.0944 | 0.5957 | 3 |
| 0.1442 | 0.4396 | 2 |
| 0.3304 | 0.2865 | 1 |

Todo `alpha > 0` baja el F1. Se elige `ccp_alpha=0.0`. El árbol de la grilla ya tiene 6 hojas, cerca del mínimo para 5 clases. El árbol antes y después de podar es el mismo.

#### Árbol final y métricas

```python
for i, nombre in enumerate(part_B, 1):
    Xtrn, Xtst = datos_arbol[nombre]
    ytrn, ytst = part_B[nombre][2], part_B[nombre][3]
    params = grid_arbol[nombre].best_params_
    antes = DecisionTreeClassifier(random_state=SEED, **params).fit(Xtrn, ytrn)
    despues = DecisionTreeClassifier(random_state=SEED, **params, ccp_alpha=alpha_sel[nombre]).fit(Xtrn, ytrn)
    pred_arbol[nombre] = despues.predict(Xtst)
    resultados.append(fila(nombre, "Árbol antes de podar", ytst, antes.predict(Xtst)))
    resultados.append(fila(nombre, "Árbol podado", ytst, pred_arbol[nombre]))
```

Resultado en test: Precision macro, Recall macro y Accuracy valen **1.000** en ambas particiones, antes y después de podar. Las matrices de confusión no tienen errores.

**Reglas del árbol** (iguales en ambas particiones):

1. Si `Na_a_K <= 14.829`: sigue la rama izquierda. Si no, es **DrogaY** (rama pura: 73 y 64 casos).
2. En la rama izquierda, `BP` separa los casos.
3. Con `BP` Alto: `Edad <= 50.5` da **DrogaA**. Si no, **DrogaB**.
4. Con `BP` Bajo o Normal: `Colesterol` y `BP` separan **DrogaC** de **DrogaX**. DrogaC aparece solo con `BP` Bajo y `Colesterol` Alto.

El umbral 14.829 queda entre el máximo de las otras clases (14.64) y el mínimo de DrogaY (15.02).

Importancias (80/20): `Na_a_K` 0.476, `BP` 0.333, `Edad` 0.136, `Colesterol` 0.054, `Sexo` 0.000. `Sexo` no participa en ningún corte.

Advertencia del notebook: con 40 y 60 observaciones de test, un 1.0 es evidencia limitada.

### 3.10 Actividad 5 — Bayes Ingenuo

**Concepto.** Naive Bayes aplica el teorema de Bayes: elige la clase con mayor probabilidad dado los atributos. Supone que los atributos son independientes entre sí dada la clase. Esa suposición es "ingenua". Funciona bien cuando las predictoras están poco correlacionadas, como en este dataset.

Variantes usadas:

| Variante | Cómo trata los atributos continuos |
|---|---|
| `MultinomialNB` con discretización | Convierte `Edad` y `Na_a_K` en intervalos de igual frecuencia (cuantiles) y los codifica one-hot. |
| `GaussianNB` | Supone que cada atributo continuo sigue una normal dentro de cada clase. |

Hipótesis: 5 intervalos rinde mejor que 3. GaussianNB podría rendir peor, porque `Na_a_K` de DrogaY es asimétrica.

```python
def nb_discreto(bins):
    return make_pipeline(
        make_column_transformer(
            (KBinsDiscretizer(n_bins=bins, encode="onehot", strategy="quantile"), ["Edad", "Na_a_K"]),
            (OneHotEncoder(), ["Sexo", "BP", "Colesterol"])),
        MultinomialNB())
```

Explicación:

- `KBinsDiscretizer(strategy="quantile")` arma intervalos con igual cantidad de observaciones.
- Las categóricas pasan por `OneHotEncoder`.
- Todo va en un pipeline. El discretizador se ajusta solo con train.

```python
etiquetas_nb = ["NB discreto, 3 intervalos", "NB discreto, 5 intervalos", "GaussianNB"]
mejor_nb = {}
for fila_ax, nombre in zip(axes, part_B):
    Xtrn_raw, Xtst_raw, ytrn, ytst = part_B[nombre]
    Xtrn, Xtst = datos_B[nombre]
    modelos = [nb_discreto(3), nb_discreto(5), GaussianNB()]
    datos_nb = [(Xtrn_raw, Xtst_raw), (Xtrn_raw, Xtst_raw), (Xtrn, Xtst)]
    mejor_f1 = 0
    for ax, etiqueta, modelo, (Xa, Xb) in zip(fila_ax, etiquetas_nb, modelos, datos_nb):
        f1_cv = cross_val_score(modelo, Xa, ytrn, cv=5, scoring="f1_macro").mean()
        pred = modelo.fit(Xa, ytrn).predict(Xb)
        resultado = fila(nombre, etiqueta, ytst, pred)
        resultado["F1 macro CV (train)"] = f1_cv
        resultados.append(resultado)
        if f1_cv > mejor_f1:
            mejor_f1, mejor_nb[nombre] = f1_cv, etiqueta
```

Explicación:

- Los dos NB discretos usan datos crudos. GaussianNB usa los datos winsorizados y estandarizados.
- Para cada modelo se calcula el F1 macro por validación cruzada sobre train.
- Se elige el mejor modelo por ese F1. El test no se usa para elegir.

| Partición | Modelo | F1 CV (train) | Precision macro | Recall macro | Accuracy |
|---|---|---|---|---|---|
| 80/20 | NB 3 intervalos | 0.691 | 0.830 | 0.811 | 0.825 |
| 80/20 | NB 5 intervalos | 0.811 | 0.926 | 0.967 | 0.925 |
| 80/20 | GaussianNB | 0.813 | 0.831 | 0.933 | 0.850 |
| 70/30 | NB 3 intervalos | 0.639 | 0.902 | 0.830 | 0.850 |
| 70/30 | NB 5 intervalos | 0.766 | 0.900 | 0.963 | 0.917 |
| 70/30 | GaussianNB | 0.843 | 0.808 | 0.933 | 0.850 |

Interpretación:

- Pasar de 3 a 5 intervalos mejora el F1 de validación. Se cumple la hipótesis.
- GaussianNB gana la validación en ambas particiones. En el 80/20 la ventaja es mínima (0.813 contra 0.811).
- En test, 5 intervalos supera a GaussianNB en Accuracy.
- Se elige GaussianNB. Elegir con el test no corresponde.
- Los bordes de los 5 intervalos de `Na_a_K` (80/20) son `[6.3, 9.9, 12.8, 16.1, 22.8, 38.2]`. El intervalo 12.8–16.1 mezcla DrogaY con otras clases. El corte del árbol (14.829) no existe en esta discretización.
- Los errores se concentran en DrogaY. GaussianNB falla en 6 de 18 casos de DrogaY (80/20) y en 9 de 27 (70/30).

### 3.11 Actividad 6 — k-NN

**Concepto.** k-NN clasifica un punto con la clase mayoritaria de sus `k` vecinos más cercanos. No entrena un modelo. Depende de la distancia, por eso los datos se estandarizan.

| Distancia | Fórmula |
|---|---|
| Euclidiana | Raíz de la suma de diferencias al cuadrado |
| Manhattan | Suma de diferencias absolutas |

Grilla: `n_neighbors` en {1, 3, 5, 7, 9} y `metric` en {euclidean, manhattan}. Son 10 combinaciones. F1 macro por validación cruzada.

Hipótesis: k-NN separa bien DrogaY por `Na_a_K`, pero trata `BP` y `Colesterol` como números. Queda por debajo del árbol.

```python
param_grid_knn = {"n_neighbors": [1, 3, 5, 7, 9], "metric": ["euclidean", "manhattan"]}
grid_knn = {}
pred_knn = {}
for nombre in part_B:
    Xtrn, Xtst = datos_B[nombre]
    ytrn, ytst = part_B[nombre][2], part_B[nombre][3]
    g = GridSearchCV(KNeighborsClassifier(), param_grid_knn, cv=5, scoring="f1_macro").fit(Xtrn, ytrn)
    grid_knn[nombre] = g
    pred_knn[nombre] = g.predict(Xtst)
    resultados.append(fila(nombre, "k-NN", ytst, pred_knn[nombre]))
    print(classification_report(ytst, pred_knn[nombre]))
```

Explicación: `classification_report` imprime Precision, Recall y F1 por clase.

| Partición | Mejor configuración | F1 CV | Precision macro | Recall macro | Accuracy |
|---|---|---|---|---|---|
| 80/20 | euclidean, k=1 | 0.862 | 0.813 | 0.897 | 0.850 |
| 70/30 | manhattan, k=9 | 0.818 | 0.935 | 0.930 | 0.917 |

Interpretación:

- Ninguna métrica es claramente mejor. La elección de `k` cambia con la partición.
- La clase más chica tiene 13 y 11 casos en train. El `k` máximo (9) queda por debajo.
- Errores del 80/20: DrogaY como DrogaX (2), como DrogaA (1) y como DrogaC (1).
- k-NN queda por debajo del árbol. La hipótesis se cumple.

### 3.12 Actividad 7 — Comparación de modelos

```python
tabla = pd.DataFrame(resultados)
comparacion = pd.DataFrame()
for nombre in part_B:
    elegidos = ["Árbol podado", mejor_nb[nombre], "k-NN"]
    comparacion = pd.concat([comparacion, tabla[(tabla["Partición"] == nombre) & tabla["Modelo"].isin(elegidos)]])
```

| Partición | Modelo | Precision macro | Recall macro | Accuracy |
|---|---|---|---|---|
| 80/20 | Árbol podado | 1.000 | 1.000 | 1.000 |
| 80/20 | GaussianNB | 0.831 | 0.933 | 0.850 |
| 80/20 | k-NN | 0.813 | 0.897 | 0.850 |
| 70/30 | Árbol podado | 1.000 | 1.000 | 1.000 |
| 70/30 | GaussianNB | 0.808 | 0.933 | 0.850 |
| 70/30 | k-NN | 0.935 | 0.930 | 0.917 |

**Modelo elegido: árbol de decisión.** Motivos:

1. Tiene las mejores métricas. Es el único sin errores.
2. Es interpretable. Son 6 reglas con 4 atributos y umbrales en unidades originales.
3. No necesita estandarizar ni winsorizar.
4. k-NN no entrega reglas. Su F1 de validación (0.862 y 0.818) es menor que el del árbol (0.977 y 0.965).
5. Naive Bayes es simple y rápido, pero rinde menos.

Limitaciones: los test son chicos (40 y 60). Un 1.0 no garantiza lo mismo con datos nuevos. Las dos particiones dan el mismo umbral (14.829) y las mismas variables. Eso sugiere reglas estables.

### 3.13 Conclusiones del TP2

**Parte A (regresión):**

- Se eliminaron 3 filas anómalas de `Profit` y 1 duplicada.
- Mejor árbol: `max_depth=10`, `min_samples_leaf=5`, `min_samples_split=2`.
- MAE de 1098.9 y 942.6. RMSE de 3496.1 y 2929.1 en los test 80/20 y 70/30.
- `RyD_Spend` domina los cortes (importancia 0.989 y 0.991). `State` vale 0.

**Parte B (clasificación):**

- `Droga` está desbalanceada. Se estratificó y se usaron métricas macro.
- `Na_a_K` separa DrogaY. `BP`, `Colesterol` y `Edad` separan las demás.
- El árbol de 6 hojas alcanza 1.000 en las métricas de ambos test.
- La validación cruzada eligió `ccp_alpha=0.0`.
- En Naive Bayes, 5 intervalos superan a 3. GaussianNB ganó la validación.
- k-NN alcanzó Accuracy de 0.850 y 0.917.

**Balance de hipótesis:**

- Cumplidas: `Profit` sube con `RyD_Spend` y `MarketingSpend`. `State` influye poco. La raíz del árbol de regresión usa `RyD_Spend`. `Na_a_K` separa DrogaY. `Sexo` no influye. 5 intervalos superan a 3. k-NN queda debajo del árbol.
- Cumplidas en parte: `Administration` tiene correlación moderada (0.74). GaussianNB rinde igual o mejor en validación, pero peor en test.
- No prevista: `Edad` ayuda a distinguir DrogaA de DrogaB.

Limitaciones: test chicos y una sola semilla (63).

---

<a id="tp3"></a>
## 4. TP3 — SVM y Random Forest (recomendación de cultivos)

### 4.1 Enunciado

Predecir el cultivo recomendado (10 clases) a partir de 16 variables de suelo y clima. Todo usa `random_state=13`.

1. Preparación de datos: nulos, duplicados, atípicos, `StandardScaler` y `LabelEncoder`.
2. SVM lineal. Explorar `C` (5 valores) con validación cruzada estratificada de 5 folds.
3. SVM RBF. Explorar `C` y `gamma` (4 valores cada uno).
4. Random Forest. Explorar `n_estimators` y `max_depth` (4 valores cada uno). Analizar `feature_importances_`.
5. Tabla comparativa, matrices de confusión y elección del modelo.

Métricas: Precision weighted, Recall weighted y Accuracy, con media y desvío de los 5 folds.

El enunciado aclara que el dataset fue **modificado a propósito**. El notebook encontró nulos, duplicados y valores imposibles.

### 4.2 Idea central del trabajo

- La limpieza pesa mucho: 198 duplicados, 1 fila con nulos y 2 filas con valores imposibles.
- El kernel lineal no alcanza (Accuracy 0.62). El RBF mejora mucho (0.885).
- El Random Forest es el mejor (0.914), el más rápido y entrega importancia de variables.

### 4.3 Librerías

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import GridSearchCV, StratifiedKFold
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix, ConfusionMatrixDisplay

SEED = 13
```

La función `numerar(n)` es la misma del TP2.

### 4.4 Preparación de datos

El archivo tiene 50004 filas y 17 columnas (16 predictoras y `clase`).

| Variable | Qué representa |
|---|---|
| `N` | Nitrógeno total en el suelo |
| `P` | Fósforo disponible (Olsen) |
| `exch_bases` | Bases intercambiables (Ca + Mg + K + Na) |
| `ph` | pH del suelo en agua |
| `soc` | Carbono orgánico del suelo |
| `arcilla` | Fracción arcillosa |
| `arena` | Fracción de arena |
| `cec` | Capacidad de intercambio catiónico |
| `temperatura` | Temperatura media anual |
| `temp_min_mensual` | Temperatura media del mes más frío |
| `temp_max_mensual` | Temperatura media del mes más cálido |
| `humedad` | Humedad relativa media anual |
| `lluvia` | Precipitación anual |
| `estacionalidad_lluvias` | Coeficiente de variación de la precipitación mensual |
| `radiacion_solar` | Radiación solar media anual |
| `elevacion` | Altura sobre el nivel del mar |
| `clase` | Cultivo recomendado (objetivo) |

Las 10 clases: algodon, arroz, banana, cafe, coco, frijol, garbanzo, lenteja, maiz y manzana.

Hipótesis previa:

- Las tres variables de temperatura están muy correlacionadas.
- `P`, `soc`, `lluvia` y `elevacion` tienen cola larga a la derecha.
- Al ser un dataset modificado, hay nulos, duplicados y valores fuera de rango.

#### Carga

```python
df = pd.read_csv("crop_recommendation_geo.csv", sep=";", decimal=",")
df.info()
```

Explicación: el CSV usa `;` como separador y `,` como decimal.

Resultado: 16 predictoras numéricas (14 continuas y 2 enteras: `lluvia` y `elevacion`). `ph`, `cec` y `humedad` tienen un nulo cada una.

#### Resumen estadístico y asimetría

```python
num_cols = df.columns.drop("clase")
print("Columnas con nulos:", df.isna().any().sum())
print(df.isna().sum()[df.isna().sum() > 0].to_string())
print("Filas duplicadas:", df.duplicated().sum())
print(df[num_cols].skew().round(2).to_string())
df.describe().T.round(2)
```

**Concepto.** La asimetría (`skew`) mide qué tan sesgada está una distribución. Un valor positivo alto indica cola larga a la derecha.

| Variable | Asimetría |
|---|---|
| `soc` | 4.74 |
| `P` | 3.90 |
| `elevacion` | 2.41 |
| `N` | 1.78 |
| `lluvia` | 1.25 |

Se confirma la parte de la hipótesis sobre las colas. `P` tiene mediana 6.67 y máximo 180.

#### Distribución de la variable objetivo

```python
cantidad = df["clase"].value_counts()
balance = pd.DataFrame({"Cantidad": cantidad, "Porcentaje": (cantidad / len(df) * 100).round(2)})
print("Razón clase mayoritaria / minoritaria:", round(cantidad.max() / cantidad.min(), 3))
```

En el archivo original, las 10 clases tienen cerca de 5000 filas. La razón es 1.0. La hipótesis de leve desbalance no se cumple. El desbalance aparece al eliminar duplicados.

#### Correlaciones

```python
corr = df[num_cols].corr(method="pearson")
sns.heatmap(corr, vmin=-1, vmax=1, center=0, cmap=sns.diverging_palette(20, 220, n=200),
            square=True, annot=True, fmt=".2f", annot_kws={"size": 7})
```

- `temperatura` con `temp_min_mensual`: 0.95. Con `temp_max_mensual`: 0.75.
- `temp_min_mensual` con `temp_max_mensual`: solo 0.52. La hipótesis se cumple en parte.
- `ph` con `humedad`: -0.78. Con `lluvia`: -0.77. Con `exch_bases`: 0.71.
- No se eliminan variables correlacionadas. La consigna no lo pide.

#### (a) Valores faltantes

```python
display(df[df.isna().any(axis=1)])
```

Los 3 nulos están en **una sola fila** (índice 25085, clase `cafe`). Se elimina. Es 1 de 50004 filas. Imputar reemplazaría 3 de sus 16 valores por constantes que no salen de ninguna medición.

#### (b) Registros duplicados

```python
print("Filas duplicadas:", df.duplicated().sum())
print(df[df.duplicated()]["clase"].value_counts().to_string())
```

Hay 198 duplicados. Por clase: lenteja 109, manzana 55, algodon 14, garbanzo 12, maiz 3, frijol 3, arroz 2.

Coinciden en las 16 variables continuas y en la clase. Es muy improbable entre dos mediciones distintas. Se tratan como copias. Se deja la primera aparición.

Motivo: si una copia queda en train y otra en test, el modelo se evalúa con un ejemplo que ya vio. Las métricas salen infladas.

#### (c) Posibles atípicos

```python
filas = []
for col in num_cols:
    q1, q3 = df[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    n = ((df[col] < q1 - 1.5 * iqr) | (df[col] > q3 + 1.5 * iqr)).sum()
    filas.append({"Variable": col, "Atípicos": n, "Porcentaje": round(n / len(df) * 100, 1),
                  "Mínimo": df[col].min(), "Máximo": df[col].max()})

# Valores físicamente imposibles
imposibles = (df["ph"] > 14) | (df["humedad"] > 100) | (df["arcilla"] > 100)
display(df[imposibles])
```

Variables con más atípicos por IQR: `soc` (7.3%), `P` (6.9%) y `elevacion` (5.6%). Son colas largas posibles. Se conservan.

Dos filas tienen valores **imposibles** y se eliminan:

| Índice | Problema |
|---|---|
| 25111 | `ph` de 25.3 (el pH no pasa de 14) |
| 30012 | `ph` de 18.0, `arcilla` de 142.4 y `humedad` de 148.1 (son porcentajes) |

**Diferencia clave:** un atípico es un valor raro pero posible. Un valor imposible es un error. Los atípicos se conservan. Los imposibles se eliminan.

#### Limpieza del conjunto

```python
df_clean = df[~imposibles].drop_duplicates().dropna()
print("Filas:", len(df), "->", len(df_clean), "| eliminadas:", len(df) - len(df_clean))
```

Resultado: 50004 a 49803 filas. Se eliminan 201: 198 duplicadas, 1 con nulos y 2 con valores imposibles.

| Clase | Cantidad |
|---|---|
| banana, cafe, coco | 5000 |
| arroz | 4999 |
| maiz, frijol | 4997 |
| garbanzo | 4988 |
| algodon | 4986 |
| manzana | 4945 |
| lenteja | 4891 |

La razón mayoritaria/minoritaria es 1.022. Es un desbalance leve. Por eso se usa Precision y Recall con promedio **weighted**.

**Concepto de weighted.** El promedio weighted pondera la métrica de cada clase por su cantidad de casos. Es adecuado cuando el desbalance es leve.

#### Codificación y estandarización

```python
le = LabelEncoder()
y = le.fit_transform(df_clean["clase"])
X = df_clean.drop(columns="clase")
print(dict(enumerate(le.classes_)))

X_std = StandardScaler().set_output(transform="pandas").fit_transform(X)
display(X_std.describe().loc[["mean", "std"]].round(3))
```

Explicación:

- `LabelEncoder` convierte las clases a enteros de 0 a 9 en orden alfabético. `algodon` es 0 y `manzana` es 9.
- `X_std` solo sirve para verificar media 0 y desvío 1, y para el boxplot.
- **Los modelos no usan `X_std`.** En los SVM el `StandardScaler` va **dentro de un pipeline**. Se ajusta en cada fold de entrenamiento. Así no hay fuga de datos.
- El Random Forest usa `X` sin estandarizar. No depende de la escala.

Los atípicos conservados llegan a 15.3 desvíos en `P`, 13.8 en `N` y 11.3 en `soc`. Las colas largas siguen en los datos.

### 4.5 Validación cruzada común

```python
skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=SEED)
scoring = {"precision": "precision_weighted", "recall": "recall_weighted", "accuracy": "accuracy"}

def mas_rapida(cv_results):
    res = pd.DataFrame(cv_results)
    mejor = res["mean_test_accuracy"].idxmax()
    umbral = res.loc[mejor, "mean_test_accuracy"] - res.loc[mejor, "std_test_accuracy"]
    return res.loc[res["mean_test_accuracy"] >= umbral, "mean_fit_time"].idxmin()
```

**Concepto de validación cruzada estratificada.** Se divide el conjunto en 5 partes (folds) con la misma proporción de clases. Cada fold actúa como test una vez. Los otros 4 entrenan. Las métricas se reportan como media ± desvío de los 5 folds.

Explicación:

- `shuffle=True` mezcla las filas antes de armar los folds. El CSV está ordenado por clase.
- Los tres algoritmos usan los mismos folds. Las comparaciones son justas.
- `scoring` pide las tres métricas del enunciado en cada fold.
- `mas_rapida` es el criterio de elección propio del grupo:
  1. Busca la configuración con mayor Accuracy media.
  2. Define un umbral: esa media menos su desvío.
  3. Entre las configuraciones sobre el umbral, elige la de menor tiempo de entrenamiento.
- Motivo: las diferencias dentro de un desvío no se distinguen de la variación entre folds. El tiempo es un criterio de la Actividad 5.
- Se pasa como `refit=mas_rapida` a `GridSearchCV`. Así el mejor modelo final es el elegido por este criterio.

### 4.6 Actividad 2 — SVM con kernel lineal

**Concepto.** Una SVM busca el hiperplano que separa las clases con el mayor margen. El parámetro `C` controla la tolerancia a errores:

- `C` chico: margen amplio, tolera errores. Riesgo de subajuste.
- `C` grande: penaliza mucho los errores. Riesgo de sobreajuste y entrenamiento lento.

Con kernel lineal la frontera es un hiperplano. Para 10 clases, `SVC` combina clasificadores binarios.

Hipótesis: los cultivos se solapan en las variables. Un hiperplano no los separa bien. Se espera Accuracy moderada y poca sensibilidad a `C`.

```python
grid_lineal = GridSearchCV(make_pipeline(StandardScaler(), SVC(kernel="linear", random_state=SEED)),
                           {"svc__C": [0.01, 0.1, 1, 10, 100]},
                           cv=skf, scoring=scoring, refit=mas_rapida, n_jobs=-1)
grid_lineal.fit(X, y)

res = pd.DataFrame(grid_lineal.cv_results_)
res_lineal = pd.DataFrame({"C": res["param_svc__C"]})
for m in scoring:
    res_lineal[m + " media"] = res["mean_test_" + m]
    res_lineal[m + " std"] = res["std_test_" + m]
res_lineal["tiempo de fit (s)"] = res["mean_fit_time"]
```

Explicación:

- `make_pipeline(StandardScaler(), SVC(...))` estandariza dentro de cada fold.
- El prefijo `svc__` en `svc__C` indica que el parámetro pertenece al paso `svc` del pipeline.
- `n_jobs=-1` usa todos los núcleos. Los folds corren en paralelo.
- Se evalúa sobre todo el conjunto limpio (`X`, `y`), como pide el enunciado.

| C | Accuracy media | Desvío | Tiempo de fit (s) |
|---|---|---|---|
| 0.01 | 0.605 | 0.004 | 44.8 |
| 0.1 | 0.618 | 0.005 | 50.4 |
| 1 | 0.622 | 0.005 | 94.6 |
| 10 | 0.623 | 0.005 | 161.2 |
| 100 | 0.623 | 0.005 | 549.0 |

Precision y Recall weighted quedan casi iguales a la Accuracy.

**Elección: C=1.** La mejor media es C=100 (0.623 ± 0.005). C=1 y C=10 quedan dentro de ese desvío. C=1 entrena en 95 s contra 161 s y 549 s.

La Accuracy se aplana desde C=1. La hipótesis se cumple: el límite lo pone la frontera lineal, no la regularización.

```python
for m in scoring:
    plt.errorbar(res_lineal["C"], res_lineal[f"{m} media"], yerr=res_lineal[f"{m} std"],
                 marker="o", capsize=3, label=m)
plt.xscale("log")
```

Explicación: `plt.xscale("log")` usa escala logarítmica en `C`, porque los valores crecen por factores de 10.

### 4.7 Actividad 3 — SVM con kernel gaussiano (RBF)

**Concepto.** El kernel RBF (gaussiano) mide similitud entre puntos según su distancia. Permite fronteras curvas. Dos parámetros:

- `C`: igual que en el lineal.
- `gamma`: ancho del kernel.
  - `gamma` chico: cada punto influye en una zona grande. La frontera es suave. Riesgo de subajuste.
  - `gamma` grande: cada punto influye en una zona chica. La frontera es compleja. Riesgo de sobreajuste.

Grilla: `C` en {0.1, 1, 10, 100} y `gamma` en {0.001, 0.01, 0.1, 1}. Son 16 combinaciones y 80 entrenamientos.

Hipótesis: el RBF mejora mucho al lineal. Con `gamma` chico hay subajuste. La mejor zona tiene `C` y `gamma` medios o altos.

```python
param_rbf = {"svc__C": [0.1, 1, 10, 100], "svc__gamma": [0.001, 0.01, 0.1, 1]}
grid_rbf = GridSearchCV(make_pipeline(StandardScaler(), SVC(kernel="rbf", random_state=SEED)),
                        param_rbf, cv=skf, scoring=scoring, refit=mas_rapida, n_jobs=-1)
grid_rbf.fit(X, y)
```

Mejores combinaciones por Accuracy:

| C | gamma | Accuracy media | Desvío | Tiempo (s) |
|---|---|---|---|---|
| 10 | 1 | 0.886 | 0.003 | 89.2 |
| 100 | 0.1 | 0.885 | 0.002 | 32.8 |
| 1 | 1 | 0.881 | 0.003 | 86.6 |
| 100 | 1 | 0.881 | 0.003 | 52.3 |
| 10 | 0.1 | 0.869 | 0.004 | 24.7 |
| 1 | 0.1 | 0.824 | 0.003 | 26.3 |
| 100 | 0.01 | 0.806 | 0.004 | 43.7 |
| 100 | 0.001 | 0.689 | 0.004 | 45.6 |
| 0.1 | 0.001 | 0.518 | 0.004 | 102.5 |

**Elección: C=100 y gamma=0.1.** La mejor media es C=10 con gamma=1 (0.886). C=100 con gamma=0.1 queda dentro de su desvío. Entrena en 33 s contra 89 s y tiene el menor desvío (0.002).

Advertencia del notebook: `C=100` está en el borde de la grilla. Valores mayores podrían rendir algo más.

```python
sns.heatmap(res_rbf.pivot(index="C", columns="gamma", values="accuracy media"),
            annot=True, fmt=".3f", cmap="viridis")
```

Explicación: `pivot` reorganiza la tabla con `C` en filas y `gamma` en columnas. El mapa de calor muestra la interacción entre ambos parámetros.

Hallazgos:

- Con `gamma=0.001` la Accuracy no pasa de 0.689, aunque `C` llegue a 100. Esa columna subajusta.
- Los valores altos (0.824 a 0.886) se concentran con `C >= 1` y `gamma >= 0.1`.
- El RBF elegido (0.885) supera al lineal (0.622) por 0.263. La hipótesis se cumple.

### 4.8 Actividad 4 — Random Forest

**Concepto.** Un Random Forest es un conjunto de árboles de decisión. Cada árbol se entrena con una muestra aleatoria de las filas y considera un subconjunto aleatorio de variables en cada corte. La predicción final es el voto de todos los árboles. Reduce el sobreajuste de un árbol solo.

| Parámetro | Efecto |
|---|---|
| `n_estimators` | Cantidad de árboles. Más árboles estabilizan, con rendimientos decrecientes. |
| `max_depth` | Profundidad máxima de cada árbol. Controla la complejidad. |

Grilla: `n_estimators` en {50, 100, 200, 500} y `max_depth` en {5, 10, 20, None}. Son 16 combinaciones y 80 entrenamientos. Se entrena con `X` sin estandarizar.

Hipótesis: el Random Forest supera al RBF. `max_depth` pesa más que `n_estimators`. Las variables de clima lideran la importancia.

```python
param_rf = {"n_estimators": [50, 100, 200, 500], "max_depth": [5, 10, 20, None]}
grid_rf = GridSearchCV(RandomForestClassifier(random_state=SEED), param_rf,
                       cv=skf, scoring=scoring, refit=mas_rapida, n_jobs=-1)
grid_rf.fit(X, y)
```

| `max_depth` | `n_estimators` | Accuracy media | Desvío | Tiempo (s) |
|---|---|---|---|---|
| None | 500 | 0.917 | 0.004 | 68.6 |
| None | 200 | 0.915 | 0.004 | 33.3 |
| None | 100 | 0.915 | 0.003 | 16.5 |
| 20 | 500 | 0.914 | 0.004 | 79.1 |
| 20 | 200 | 0.914 | 0.004 | 32.0 |
| None | 50 | 0.914 | 0.004 | 8.5 |
| 20 | 100 | 0.912 | 0.003 | 16.8 |
| 20 | 50 | 0.911 | 0.003 | 8.1 |
| 10 | 500 | 0.843 | 0.005 | 56.0 |
| 10 | 50 | 0.839 | 0.004 | 6.2 |
| 5 | 500 | 0.646 | 0.006 | 31.9 |
| 5 | 50 | 0.639 | 0.006 | 3.3 |

**Elección: `max_depth=None` y 50 árboles.** La mejor media es 0.917 (500 árboles). Seis configuraciones quedan dentro de su desvío. La elegida llega a 0.914 y entrena en 8 s contra 69 s.

Hallazgos:

- `max_depth` pesa mucho. La Accuracy ronda 0.64 con profundidad 5, 0.84 con 10 y 0.91 con 20 o None.
- `n_estimators` pesa poco. De 50 a 500 árboles con `max_depth=None` la Accuracy sube 0.003. Es menos que el desvío.

#### Importancia de variables

```python
importancias = pd.DataFrame({"features": X.columns, "importances": grid_rf.best_estimator_.feature_importances_})
importancias = importancias.sort_values(by="importances", ascending=False)
```

Explicación: `feature_importances_` mide cuánto reduce cada variable la impureza, promediado sobre todos los árboles.

| Variable | Importancia |
|---|---|
| `temp_min_mensual` | 0.110 |
| `temperatura` | 0.090 |
| `lluvia` | 0.090 |
| `radiacion_solar` | 0.089 |
| `temp_max_mensual` | 0.088 |
| `humedad` | 0.088 |
| `estacionalidad_lluvias` | 0.074 |
| `elevacion` | 0.072 |
| `ph`, `cec`, `P` | 0.041 |
| `arena`, `exch_bases` | 0.040 |
| `soc` | 0.039 |
| `arcilla` | 0.032 |
| `N` | 0.026 |

Las 8 variables de clima y ubicación suman 0.70. Ninguna variable de suelo supera 0.041. La hipótesis se cumple.

Advertencia: `temperatura` y `temp_min_mensual` tienen correlación de 0.95. La importancia se reparte entre ellas.

### 4.9 Actividad 5 — Comparación de modelos

```python
grids = {"SVM lineal": grid_lineal, "SVM RBF": grid_rbf, "Random Forest": grid_rf}
filas = []
for nombre, g in grids.items():
    res = pd.DataFrame(g.cv_results_)
    i = g.best_index_
    fila = {"algoritmo": nombre, "configuración": g.best_params_}
    for m in scoring:
        fila[m + " media"] = res.loc[i, "mean_test_" + m]
        fila[m + " std"] = res.loc[i, "std_test_" + m]
    fila["tiempo de fit (s)"] = res.loc[i, "mean_fit_time"]
    filas.append(fila)
```

Explicación: `g.best_index_` es la fila de `cv_results_` que corresponde a la configuración elegida por `mas_rapida`.

| Algoritmo | Configuración | Precision | Recall | Accuracy | Desvío | Tiempo (s) |
|---|---|---|---|---|---|---|
| SVM lineal | C=1 | 0.622 | 0.622 | 0.622 | 0.005 | 94.6 |
| SVM RBF | C=100, gamma=0.1 | 0.884 | 0.885 | 0.885 | 0.002 | 32.8 |
| Random Forest | `max_depth=None`, 50 árboles | 0.913 | 0.914 | 0.914 | 0.004 | 8.5 |

El Random Forest supera al RBF por 0.029, más de siete veces su desvío. El RBF es el más estable (desvío 0.002).

#### Matrices de confusión

```python
entrena, prueba = next(skf.split(X, y))
modelos = {
    "SVM lineal (C=1)": make_pipeline(StandardScaler(), SVC(kernel="linear", C=1, random_state=SEED)),
    "SVM RBF (C=100, gamma=0.1)": make_pipeline(StandardScaler(), SVC(kernel="rbf", C=100, gamma=0.1, random_state=SEED)),
    "Random Forest (max_depth=None, 50 árboles)": RandomForestClassifier(n_estimators=50, max_depth=None, random_state=SEED),
}
for ax, (nombre, modelo) in zip(axes, modelos.items()):
    pred = modelo.fit(X.iloc[entrena], y[entrena]).predict(X.iloc[prueba])
    cm = confusion_matrix(y[prueba], pred)
    ConfusionMatrixDisplay(cm, display_labels=le.classes_).plot(ax=ax, colorbar=False, xticks_rotation=45)
```

Explicación:

- `next(skf.split(X, y))` toma solo el primer fold. Devuelve los índices de entrenamiento y de prueba.
- Se entrena cada configuración elegida con los otros 4 folds. Se predice el primer fold.
- `confusion_matrix` cuenta, por cada clase real, a qué clase predijo el modelo.

Resultados del primer fold:

| Modelo | Accuracy |
|---|---|
| SVM lineal | 0.619 |
| SVM RBF | 0.885 |
| Random Forest | 0.911 |

Todos quedan dentro de un desvío de su media de validación cruzada.

Hallazgos:

- El lineal confunde más clases. Su mayor error es banana predicha como cafe (205 veces). Su Recall por clase va de 0.391 (maiz) a 0.899 (lenteja).
- `maiz` es la clase más difícil en los tres modelos. Recall: 0.391 (lineal), 0.728 (RBF), 0.767 (Random Forest).
- `garbanzo` se confunde con `lenteja` en RBF y Random Forest (49 y 50 veces).
- El Random Forest acierta más que el RBF en las diez clases.

#### Modelo elegido: Random Forest

1. Mejores métricas: Accuracy 0.914 contra 0.885 y 0.622.
2. Su desvío (0.004) duplica al del RBF, pero es chico frente a la diferencia de 0.029.
3. Entrena en 8 s por fold, contra 33 s y 95 s.
4. Entrega la importancia de las variables. Un SVM con kernel no lineal es difícil de interpretar.

El lineal queda descartado por su Accuracy. El RBF es la segunda opción y el más estable.

### 4.10 Conclusiones del TP3

- Se eliminaron 201 de 50004 filas: 198 duplicadas, una con 3 nulos y dos con valores imposibles.
- Se conservaron los atípicos por IQR, porque son colas largas posibles.
- El conjunto limpio tiene 49803 filas y un desbalance leve (razón 1.022). Aparece recién al eliminar duplicados.
- Accuracy media: 0.622 (lineal), 0.885 (RBF) y 0.914 (Random Forest).
- El Random Forest gana en métricas y tiempo. Las 8 variables de clima y ubicación suman 0.70 de importancia.
- Todas las hipótesis se cumplieron, salvo dos. La de temperaturas se cumplió en parte (0.52 entre mínima y máxima). La del desbalance no se cumplió en el archivo original.

Limitaciones:

- El RBF elegido queda en el borde de la grilla (`C=100`).
- La matriz de confusión usa un solo fold.
- La importancia sale de un modelo entrenado con todos los datos.
- Los tiempos se midieron con los folds en paralelo.
- Se usó una sola semilla (13).

---

<a id="comparacion"></a>
## 5. Comparación entre los tres trabajos

### 5.1 Flujo común

Los tres trabajos siguen el mismo orden:

1. EDA: estructura, distribuciones, correlaciones.
2. Limpieza: errores, nulos, duplicados y atípicos.
3. Codificación y estandarización.
4. Modelado con hiperparámetros explorados de forma sistemática.
5. Interpretación contrastada con una hipótesis previa.
6. Conclusiones y limitaciones.

### 5.2 Decisiones de limpieza

| Problema | TP1 | TP2 | TP3 |
|---|---|---|---|
| Errores de escritura | Corregir mayúsculas y reemplazar `'.'` por nulo | — | — |
| Nulos | Eliminar filas vacías. Imputar `Sexo` con la moda por especie | Sin nulos | Eliminar la fila con 3 nulos |
| Duplicados | — | Eliminar 1 | Eliminar 198 |
| Atípicos | Ninguno | Eliminar 3 filas anómalas. Conservar el resto | Conservar colas. Eliminar 2 filas imposibles |

### 5.3 Prevención de fuga de datos

| Trabajo | Mecanismo |
|---|---|
| TP2 | `fit_transform` solo en train. `transform` en test. |
| TP2 | Duplicado eliminado antes de dividir. |
| TP3 | `StandardScaler` dentro de un `Pipeline`, ajustado en cada fold. |
| TP3 | Duplicados eliminados antes de la validación cruzada. |

### 5.4 Métodos de selección de hiperparámetros

| Trabajo | Método | Criterio |
|---|---|---|
| TP1 | Gráficos y métricas de cohesión (Silhouette, GAP, error de reconstrucción, KL) | Interpretación visual y regla de Tibshirani |
| TP2 | `GridSearchCV` con 5 folds sobre train | RMSE (regresión) y F1 macro (clasificación) |
| TP3 | `GridSearchCV` con `StratifiedKFold` sobre todo el conjunto | Menor tiempo dentro de un desvío de la mejor Accuracy |

### 5.5 Glosario rápido

| Término | Significado |
|---|---|
| Estandarizar | Restar la media y dividir por el desvío. Cada variable queda con media 0 y desvío 1. |
| IQR | Rango entre el percentil 25 y el 75. Un atípico queda a más de 1.5 IQR de los cuartiles. |
| Fuga de datos | Que información del test influya en el entrenamiento o en el preprocesamiento. |
| Estratificar | Mantener la proporción de clases al dividir los datos. |
| Validación cruzada | Dividir en folds y rotar cuál sirve de test. |
| Macro | Promedio de una métrica por clase, sin ponderar. |
| Weighted | Promedio de una métrica por clase, ponderado por cantidad de casos. |
| Sobreajuste | El modelo memoriza el train y falla con datos nuevos. |
| Subajuste | El modelo es demasiado simple y falla incluso en train. |
| Winsorizar | Limitar los valores extremos a un límite, sin eliminar filas. |
| Inercia | Suma de distancias cuadradas de cada punto a su centroide. |
| Silhouette | Qué tan bien separado está cada punto de los otros clusters. De -1 a 1. |
| GAP | Compara la dispersión real con la de datos aleatorios. |
| `C` en SVM | Penalización de errores. Alto es estricto. |
| `gamma` en RBF | Ancho del kernel. Alto es una frontera más compleja. |
