# Minería de Datos (TUIA, 2026): código comentado y explicado

Repositorio: <https://github.com/winttita/TP_MD_Frank_Winter> (commit `90c1e14`). Integrantes: Maximiliano Frank y Federico Winter.

**Cómo leerlo**
- Los comentarios que empiezan con `# >>` son agregados para esta guía. El resto del código y de los comentarios es el original.
- Las salidas están copiadas de los notebooks y recortadas. No volví a ejecutar el código.
- Cada TP tiene: flujo general, librerías, código paso a paso y puntos a revisar antes de una defensa.

> El `README.md` del repo está desactualizado: marca el TP2 y el TP3 como pendientes, y describe para el TP3 un dataset (`dxCropRecommendation.csv`, 12 clases) distinto del que usa el notebook (`crop_recommendation_geo.csv`, 10 clases).

## Índice
1. [TP1: reducción de dimensionalidad y clustering](#tp1)
2. [TP2: árboles de decisión, Naive Bayes y k-NN](#tp2)
3. [TP3: SVM y Random Forest](#tp3)

---
<a id="tp1"></a>
# TP1: reducción de dimensionalidad y clustering (Palmer Penguins)

**Pregunta de fondo:** ¿las medidas del cuerpo alcanzan para separar las tres especies de pingüinos sin decirle al modelo cuál es cuál?

**Flujo:** cargar → explorar → limpiar → codificar → estandarizar → reducir dimensiones (PCA, Isomap, t-SNE) → agrupar (K-means, jerárquico) → comparar con la especie real.

| Librería / herramienta | Para qué se usa |
|---|---|
| `pandas` | Leer el CSV y trabajar la tabla (filtrar, agrupar, contar) |
| `numpy` | Cálculo numérico: sumas acumuladas, logaritmos, datos aleatorios |
| `matplotlib` / `seaborn` | Gráficos. seaborn simplifica los estadísticos |
| `StandardScaler` | Dejar cada variable con media 0 y desvío 1 |
| `PCA` | Reducción lineal: ejes nuevos que concentran la varianza |
| `Isomap` | Reducción no lineal que respeta distancias a lo largo de un grafo de vecinos |
| `TSNE` | Reducción no lineal para visualizar: mantiene juntos a los vecinos |
| `KMeans`, `AgglomerativeClustering` | Agrupar sin usar etiquetas |
| `silhouette_score` | Medir qué tan compactos y separados quedan los grupos |
| `scipy` (`linkage`, `dendrogram`, `connected_components`) | Dendrograma y chequeo del grafo de Isomap |

## 0. Librerías y datos

```python
# Manejo de datos
import pandas as pd
import numpy as np
import warnings

# Visualización
import matplotlib.pyplot as plt
import seaborn as sns

# Preprocesamiento
# >> Todo modelo basado en distancias necesita las variables en la misma escala
from sklearn.preprocessing import StandardScaler

# Reducción de dimensionalidad
from sklearn.decomposition import PCA
from sklearn.manifold import Isomap, TSNE
from scipy.sparse.csgraph import connected_components

sns.set_theme(style="whitegrid")
pd.set_option('display.max_columns', None)

# Ocultamos advertencias de versión (pandas) y de rendimiento (Isomap) para que las salidas se lean mejor
warnings.filterwarnings('ignore')
```

```python
# >> El archivo usa ';' como separador
df = pd.read_csv('./Data/penguins_size.csv', sep=';')

# El CSV termina cada fila con ';;', lo que genera columnas vacías 'Unnamed'
# >> Los ';;' al final de cada fila crean columnas vacías: se descartan
df = df.drop(columns=[c for c in df.columns if c.startswith('Unnamed')])

df.head()
```

## 1. Análisis exploratorio (EDA)

Antes de modelar hay que saber qué tipos de datos hay y qué está roto.

```python
# >> shape[1] = cantidad de columnas
df.shape[1], df.columns.tolist()
```

```python
len(df)
```

```python
# >> Tipo de cada columna y cantidad de valores no nulos
df.info()
```

```python
# num_columns (las 4 medidas morfológicas) se reutiliza en todo el notebook
# >> Separar por tipo permite aplicar cada paso solo donde corresponde
cat_columns = list(df.select_dtypes(include='object').columns)
num_columns = list(df.select_dtypes(include='number').columns)

print(f"Variables categóricas ({len(cat_columns)}): {cat_columns}")
print(f"Variables continuas/numéricas ({len(num_columns)}): {num_columns}")
```

```python
for col in cat_columns:
    df[col] = df[col].astype('category')
```

```python
# >> Media, desvío, mínimo, cuartiles y máximo
df.describe()
```

```python
for col in cat_columns:
    print(f"Distribución de la columna '{col}':")
    # >> dropna=False muestra también los nulos
    print(df[col].value_counts(dropna=False))
    print()
```

**Output** (del notebook, resumido):

```text
Adelie Penguin       154      MALE      170
Gentoo penguin       125      FEMALE    166
Chinstrap penguin     68      NaN        10
                              .           1   <- error de carga
```

### Gráficos exploratorios
Histogramas (forma de cada variable), pairplot (qué pares separan especies), correlación (variables redundantes) y boxplots por especie.

```python
# >> Grilla de 2x2: un gráfico por variable
fig, axes = plt.subplots(2, 2, figsize=(12, 8))
for ax, col in zip(axes.ravel(), num_columns):
    # >> kde=True agrega la curva de densidad
    sns.histplot(df[col], kde=True, ax=ax, color='steelblue')
    ax.set_title(col)
    ax.set_ylabel('Frecuencia')
fig.suptitle('Distribución de las variables numéricas')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 1: Distribución de las cuatro variables numéricas (histograma y KDE).', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# >> hue colorea por especie: sirve para ver si ya hay grupos
g = sns.pairplot(df, hue='Especie', palette='Set2', diag_kind='kde')
g.figure.suptitle('Relaciones entre variables por especie', y=1.02)
plt.figtext(0.5, -0.01, 'Figura 2: Relaciones entre pares de variables, coloreadas por especie (pairplot).', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# >> Correlación de Pearson: de -1 a 1, relación lineal
corr = df[num_columns].corr()

plt.figure(figsize=(6, 5))
sns.heatmap(corr, annot=True, fmt=".2f", cmap='coolwarm', vmin=-1, vmax=1)
plt.title("Correlación entre variables numéricas")
plt.figtext(0.5, -0.01, 'Figura 3: Matriz de correlación entre las variables numéricas.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
fig, axes = plt.subplots(2, 2, figsize=(12, 8))
for ax, col in zip(axes.ravel(), num_columns):
    sns.boxplot(data=df, x='Especie', y=col, hue='Especie', palette='Set2', ax=ax, legend=False)
    ax.set_title(col)
    ax.tick_params(axis='x', rotation=15)
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 4: Boxplots de cada variable numérica por especie.', ha='center', va='top', fontsize=12)
plt.show()
```

Resultado clave: `Longitud Aleta` y `Masa corporal` tienen correlación 0.87, o sea que aportan información parecida. Eso anticipa que PCA va a poder comprimir.

## 1c. Limpieza

```python
# 1) Normalizamos el formato de 'Especie'
# >> strip saca espacios y title unifica mayúsculas
df['Especie'] = df['Especie'].astype(str).str.strip().str.title().astype('category')
df['Especie'].value_counts()
```

```python
# 2) El valor '.' en 'Sexo' es un error de carga -> lo tratamos como nulo
# >> El '.' se convierte en nulo real
df['Sexo'] = df['Sexo'].astype(str).replace({'.': np.nan, 'nan': np.nan}).astype('category')
df['Sexo'].value_counts(dropna=False)
```

```python
# >> Nulos por columna
df.isna().sum()
```

```python
print("Filas con al menos un nulo:", df.isna().any(axis=1).sum())
# >> axis=1: filas con al menos un nulo
df[df.isna().any(axis=1)]
```

```python
# 1) Eliminamos las filas completamente vacías (sin ningún dato morfológico)
# >> all(axis=1): True solo si faltan las 4 medidas
filas_vacias = df[num_columns].isna().all(axis=1)
print("Filas completamente vacías a eliminar:", filas_vacias.sum())

# >> ~ niega la máscara: nos quedamos con el resto
df = df[~filas_vacias].copy()
df.isna().sum()
```

```python
# 2) Imputamos 'Sexo' con la moda por especie
# >> Imputación por grupo: cada nulo toma el sexo más frecuente de su especie
# >> transform devuelve una columna del mismo largo que la original
df['Sexo'] = df.groupby('Especie', observed=True)['Sexo'].transform(
    lambda x: x.fillna(x.mode().iloc[0] if not x.mode().empty else np.nan))

df.isna().sum()
```

```python
print("Filas finales en el dataset:", len(df))
df['Sexo'].value_counts()
```

**Ejemplo de imputación por grupo:**

```python
s = pd.DataFrame({'esp':['A','A','A','B','B'], 'sexo':['M','M',None,'F',None]})
s.groupby('esp')['sexo'].transform(lambda x: x.fillna(x.mode().iloc[0])).tolist()
```

Output:
```text
['M', 'M', 'M', 'F', 'F']
```

### Valores atípicos

```python
# Atípico: valor fuera de [Q1 - 1.5*IQR, Q3 + 1.5*IQR]
for col in num_columns:
    q1 = df[col].quantile(0.25)
    q3 = df[col].quantile(0.75)
    # >> IQR = ancho del 50% central de los datos
    iqr = q3 - q1
    lower_bound = q1 - 1.5 * iqr
    upper_bound = q3 + 1.5 * iqr
    # >> Atípico = fuera de 1.5 IQR por debajo de Q1 o por encima de Q3
    outliers = df[(df[col] < lower_bound) | (df[col] > upper_bound)]
    print(f"Cantidad de atípicos en {col}: {len(outliers)} | {len(outliers)/len(df) * 100:.2f}%")
```

**Output** (del notebook, resumido):

```text
0 atípicos en las cuatro variables
```

## 1d y 1e. Codificación y estandarización

Los modelos trabajan con números. La especie codificada solo sirve para identificar puntos, no para entrenar.

```python
especie_map = {'Adelie Penguin': 0, 'Chinstrap Penguin': 1, 'Gentoo Penguin': 2}
df['Especie_cod'] = df['Especie'].map(especie_map)
```

```python
df['Sexo_cod'] = df['Sexo'].map({'MALE': 0, 'FEMALE': 1})
df[['Especie', 'Especie_cod', 'Sexo', 'Sexo_cod']].head()
```

Sin estandarizar, la masa (miles de gramos) dominaría cualquier distancia frente a los milímetros.

```python
# df queda en unidades originales para los gráficos; df_scaled se usa en los modelos
# >> Calcula z = (x - media) / desvío
scaler = StandardScaler()
# >> Se copia para conservar df en unidades originales
df_scaled = df.copy()
# >> fit aprende media y desvío; transform los aplica
df_scaled[num_columns] = scaler.fit_transform(df[num_columns])

df_scaled[num_columns].describe().loc[['mean', 'std']]
```

**Output** (del notebook, resumido):

```text
mean ≈ 0 (del orden de 1e-16)   std = 1.0015
```

El desvío da 1.0015 y no 1 porque `StandardScaler` divide por n y `describe()` de pandas por n-1.

```python
df_scaled.head()
```

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
sns.boxplot(data=df[num_columns], ax=axes[0])
axes[0].set_title("Boxplot de variables numéricas (original)")
axes[0].tick_params(axis='x', rotation=20)

sns.boxplot(data=df_scaled[num_columns], ax=axes[1])
axes[1].set_title("Boxplot de variables numéricas (escalado)")
axes[1].tick_params(axis='x', rotation=20)

plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 5: Boxplots de las variables numéricas antes y después de estandarizar.', ha='center', va='top', fontsize=12)
plt.show()
```

## 2. PCA

**Para qué:** pasar de 4 variables a 2 o 3 ejes nuevos, perdiendo la menor varianza posible.

```python
# Ajustamos PCA sobre las variables numéricas ya estandarizadas (df_scaled)
# >> Sin n_components calcula las 4; después se decide cuántas usar
# >> set_output devuelve un DataFrame (columnas pca0..pca3)
pca = PCA().set_output(transform="pandas")
df_pca = pca.fit_transform(df_scaled[num_columns])

# Agregamos Especie y Especie_cod para poder identificar cada punto en las visualizaciones
# >> La especie se agrega después de ajustar: PCA nunca la vio
df_pca[['Especie', 'Especie_cod']] = df_scaled[['Especie', 'Especie_cod']].values
df_pca.head()
```

### ¿Cuántas componentes? Tres criterios

```python
# Varianza explicada por cada componente y varianza acumulada
# >> Proporción de varianza que explica cada componente
var_exp = pca.explained_variance_ratio_
# >> Suma acumulada
var_cum = np.cumsum(var_exp)

fig, ax = plt.subplots(figsize=(8, 5))
ax.bar(range(1, len(var_exp) + 1), var_exp, alpha=0.7, label='Varianza explicada')
ax.plot(range(1, len(var_exp) + 1), var_cum, color='red', marker='o', label='Varianza acumulada')
for i, (v, c) in enumerate(zip(var_exp, var_cum), start=1):
    ax.text(i, v + 0.02, f"{v:.2f}", ha='center', fontsize=9)
    ax.text(i, c + 0.02, f"{c:.2f}", ha='center', color='red', fontsize=9)
ax.set_xlabel('Componente principal')
ax.set_ylabel('Proporción de varianza')
ax.set_title('Varianza explicada y acumulada — PCA')
ax.set_xticks(range(1, len(var_exp) + 1))
ax.legend()
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 6: Varianza explicada por componente y varianza acumulada en PCA.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# Autovalores = varianza explicada en unidades originales (no como proporción)
# >> Kaiser: conservar componentes con autovalor > 1 (aportan más que una variable original)
eigenvalues = pca.explained_variance_
print("Autovalores:", np.round(eigenvalues, 3))
print("Componentes con autovalor > 1:", (eigenvalues > 1).sum())
```

**Output** (del notebook, resumido):

```text
Autovalores: [2.767 0.777 0.36  0.107]
Componentes con autovalor > 1: 1
```

```python
fig, ax = plt.subplots(figsize=(7, 5))
ax.plot(range(1, len(var_exp) + 1), var_exp, 'o-', linewidth=2, color='steelblue')
ax.set_xlabel('Componente principal')
ax.set_ylabel('Proporción de varianza explicada')
ax.set_title('Gráfico del codo — PCA')
ax.set_xticks(range(1, len(var_exp) + 1))
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 7: Gráfico del codo de PCA.', ha='center', va='top', fontsize=12)
plt.show()
```

Varianza acumulada (88.4% con 2) y codo indican **2**; Kaiser indica 1. Se eligen 2.

### Visualización e interpretación

```python
plt.figure(figsize=(8, 6))
sns.scatterplot(data=df_pca, x='pca0', y='pca1', hue='Especie', palette='Set2', s=60)
plt.xlabel(f'PC1 ({var_exp[0]*100:.1f}% var.)')
plt.ylabel(f'PC2 ({var_exp[1]*100:.1f}% var.)')
plt.title('PCA: primeras dos componentes')
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 8: Proyección de PCA en 2 componentes, coloreada por especie.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# Cargas de cada variable en las componentes y valor medio de cada especie
# >> Cargas: cuánto pesa cada variable original en cada componente
display(pd.DataFrame(pca.components_, columns=num_columns, index=['PC1', 'PC2', 'PC3', 'PC4']).round(2))
# >> Posición media de cada especie en los ejes nuevos
display(df_pca.groupby('Especie')[['pca0', 'pca1', 'pca2']].mean().round(2))
```

**Output** (del notebook, resumido):

```text
     LongCulmen  ProfCulmen  LongAleta  Masa
PC1        0.46       -0.40       0.58  0.55
PC2        0.59        0.80       0.00  0.09

            Adelie  Chinstrap  Gentoo
pca0 (PC1)   -1.46      -0.38    2.01   <- separa Gentoo
pca1 (PC2)   -0.12       0.99   -0.39   <- ayuda con Chinstrap
```

```python
fig = plt.figure(figsize=(10, 8))
# >> projection='3d' habilita el eje z
ax = fig.add_subplot(111, projection='3d')

for especie, color in zip(sorted(df_pca['Especie'].unique()), sns.color_palette('Set2', 3)):
    subset = df_pca[df_pca['Especie'] == especie]
    ax.scatter(subset['pca0'], subset['pca1'], subset['pca2'], label=especie, color=color, s=40, alpha=0.8)

ax.set_xlabel('PC1')
ax.set_ylabel('PC2')
ax.set_zlabel('PC3')
ax.set_title('PCA: primeras tres componentes')
ax.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.figtext(0.5, -0.01, 'Figura 9: Proyección de PCA en 3 componentes, coloreada por especie.', ha='center', va='top', fontsize=12)
plt.show()
```

## 3. Isomap

**Para qué:** si los datos forman una superficie curva, medir en línea recta engaña. Isomap une cada punto con sus `k` vecinos y mide distancias recorriendo ese grafo.

```python
# Probamos distintos valores de n_neighbors y guardamos el modelo y la proyección de cada uno
resultados_isomap = {}
for k in [5, 15, 30, 50]:
    # >> n_neighbors: pocos = estructura local; muchos = se acerca a algo lineal
    modelo = Isomap(n_neighbors=k, n_components=2)
    proyeccion = modelo.fit_transform(df_scaled[num_columns])
    resultados_isomap[k] = (modelo, proyeccion)
    # >> Cuenta pedazos sueltos del grafo (2 = hay un grupo sin conexión con el resto)
    n_conexas = connected_components(modelo.nbrs_.kneighbors_graph())[0]
    print(f"n_neighbors={k:2d} | error de reconstrucción: {modelo.reconstruction_error():.4f} | componentes conexas del grafo: {n_conexas}")
```

**Output** (del notebook, resumido):

```text
n_neighbors= 5 | error de reconstrucción: 0.6671 | componentes conexas: 2
n_neighbors=15 | error de reconstrucción: 0.4474 | componentes conexas: 2
n_neighbors=30 | error de reconstrucción: 0.3759 | componentes conexas: 2
n_neighbors=50 | error de reconstrucción: 0.3474 | componentes conexas: 2
```

```python
fig, axes = plt.subplots(1, 4, figsize=(24, 5))
for ax, k in zip(axes, [5, 15, 30, 50]):
    _, proyeccion = resultados_isomap[k]
    sns.scatterplot(x=proyeccion[:, 0], y=proyeccion[:, 1], hue=df_scaled['Especie'].values,
                     palette='Set2', s=40, ax=ax, legend=(k == 50))
    ax.set_title(f'Isomap (n_neighbors={k})')
    ax.set_xlabel('Componente 1')
    ax.set_ylabel('Componente 2')
# Leyenda sólo en el último gráfico, fuera del área de los puntos
if axes[-1].get_legend() is not None:
    axes[-1].legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 10: Isomap con 2 componentes para 5, 15, 30 y 50 vecinos.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# Ajustamos Isomap con 3 componentes para cada valor de n_neighbors y graficamos cada par de componentes
# >> Con 3 componentes hay 3 vistas 2D posibles
pares = [(0, 1), (0, 2), (1, 2)]
fig, axes = plt.subplots(4, 3, figsize=(18, 20))
for fila, k in zip(axes, [5, 15, 30, 50]):
    proyeccion = Isomap(n_neighbors=k, n_components=3).fit_transform(df_scaled[num_columns])
    for ax, (i, j) in zip(fila, pares):
        sns.scatterplot(x=proyeccion[:, i], y=proyeccion[:, j], hue=df_scaled['Especie'].values,
                        palette='Set2', s=30, ax=ax, legend=(k == 5 and (i, j) == (1, 2)))
        ax.set_title(f'Isomap (n_neighbors={k}) — Componente {i + 1} vs {j + 1}')
        ax.set_xlabel(f'Componente {i + 1}')
        ax.set_ylabel(f'Componente {j + 1}')
if axes[0, -1].get_legend() is not None:
    axes[0, -1].legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 11: Isomap con 3 componentes: cada par de componentes para 5, 15, 30 y 50 vecinos.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# Error de reconstrucción según n_neighbors y n_components
# >> Dos bucles: todas las combinaciones de vecinos y componentes
for k in [5, 15, 30, 50]:
    for n in [1, 2, 3, 4]:
        modelo = Isomap(n_neighbors=k, n_components=n).fit(df_scaled[num_columns])
        print(f"n_neighbors={k:2d} | n_components={n} | error de reconstrucción: {modelo.reconstruction_error():.4f}")
    print()
```

```python
# Nos quedamos con n_neighbors=15 (mejor equilibrio, ver análisis anterior) y ajustamos el modelo final
# >> Modelo elegido: 15 vecinos, 2 componentes
isomap_final = Isomap(n_neighbors=15, n_components=2)
proyeccion_final = isomap_final.fit_transform(df_scaled[num_columns])

plt.figure(figsize=(8, 6))
sns.scatterplot(x=proyeccion_final[:, 0], y=proyeccion_final[:, 1],
                hue=df_scaled['Especie'].values, palette='Set2', s=60)
plt.xlabel('Componente 1')
plt.ylabel('Componente 2')
plt.title('Isomap (n_neighbors=15) — 2 componentes')
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 12: Isomap final (n_neighbors=15, 2 componentes).', ha='center', va='top', fontsize=12)
plt.show()
```

## 4. t-SNE

**Para qué:** visualizar grupos. Mantiene cerca a los puntos que eran vecinos. Las distancias *entre* grupos y sus tamaños no se interpretan.

- `perplexity`: cantidad aproximada de vecinos que mira cada punto.
- `max_iter`: pasos de optimización.
- Divergencia KL: error final (menor es mejor, pero no sirve para comparar perplejidades distintas).

```python
# Probamos distintas perplexities y guardamos el modelo y la proyección de cada una.
# init='pca' y random_state fijo hacen que el resultado sea reproducible
resultados_tsne = {}
for perp in [10, 30, 50]:
    # >> random_state fijo para obtener siempre el mismo dibujo
    modelo = TSNE(n_components=2, perplexity=perp, max_iter=1000, init='pca', random_state=42)
    proyeccion = modelo.fit_transform(df_scaled[num_columns].to_numpy())
    resultados_tsne[perp] = (modelo, proyeccion)
    print(f"perplexity={perp:2d} | divergencia KL final: {modelo.kl_divergence_:.4f}")
```

**Output** (del notebook, resumido):

```text
perplexity=10 | KL: 0.5511
perplexity=30 | KL: 0.3726
perplexity=50 | KL: 0.2524
```

```python
fig, axes = plt.subplots(1, 3, figsize=(18, 5))
for ax, perp in zip(axes, [10, 30, 50]):
    _, proyeccion = resultados_tsne[perp]
    sns.scatterplot(x=proyeccion[:, 0], y=proyeccion[:, 1], hue=df_scaled['Especie'].values,
                     palette='Set2', s=40, ax=ax, legend=(perp == 50))
    ax.set_title(f't-SNE (perplexity={perp})')
    ax.set_xlabel('Componente 1')
    ax.set_ylabel('Componente 2')
# Leyenda sólo en el último gráfico, fuera del área de los puntos
if axes[-1].get_legend() is not None:
    axes[-1].legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 13: t-SNE con perplejidades de 10, 30 y 50 y 1000 iteraciones.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# Combinamos perplexity y max_iter y graficamos cada embedding (2 componentes).
# sklearn exige max_iter >= 250: las primeras 250 iteraciones son de exageración temprana.
perplexities = [10, 30, 50]
iteraciones = [300, 500, 1000, 2000]

# >> Grilla 3x4: filas = perplejidad, columnas = iteraciones
fig, axes = plt.subplots(len(perplexities), len(iteraciones), figsize=(22, 15))
for fila, perp in zip(axes, perplexities):
    for ax, it in zip(fila, iteraciones):
        modelo = TSNE(n_components=2, perplexity=perp, max_iter=it, init='pca', random_state=42)
        proyeccion = modelo.fit_transform(df_scaled[num_columns].to_numpy())
        sns.scatterplot(x=proyeccion[:, 0], y=proyeccion[:, 1], hue=df_scaled['Especie'].values,
                        palette='Set2', s=30, ax=ax, legend=(perp == 10 and it == 2000))
        ax.set_title(f'perplexity={perp}, max_iter={it} | KL={modelo.kl_divergence_:.3f}')
        ax.set_xlabel('Componente 1')
        ax.set_ylabel('Componente 2')
if axes[0, -1].get_legend() is not None:
    axes[0, -1].legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 14: t-SNE para cada combinación de perplejidad y max_iter.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# Variamos n_components con perplexity=30 y max_iter=1000 (barnes_hut admite hasta 3 componentes)
for n in [1, 2, 3]:
    modelo = TSNE(n_components=n, perplexity=30, max_iter=1000, init='pca', random_state=42)
    modelo.fit(df_scaled[num_columns].to_numpy())
    print(f"n_components={n} | divergencia KL final: {modelo.kl_divergence_:.4f}")
```

```python
# Modelo final con los valores elegidos: perplexity=30, max_iter=1000 y 2 componentes
tsne_final = TSNE(n_components=2, perplexity=30, max_iter=1000, init='pca', random_state=42)
proyeccion_tsne_final = tsne_final.fit_transform(df_scaled[num_columns].to_numpy())

plt.figure(figsize=(8, 6))
sns.scatterplot(x=proyeccion_tsne_final[:, 0], y=proyeccion_tsne_final[:, 1],
                hue=df_scaled['Especie'].values, palette='Set2', s=60)
plt.xlabel('Componente 1')
plt.ylabel('Componente 2')
plt.title('t-SNE (perplexity=30) — 2 componentes')
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 15: t-SNE final (perplexity=30, max_iter=1000, 2 componentes).', ha='center', va='top', fontsize=12)
plt.show()
```

## 5. K-means

**Para qué:** formar `k` grupos asignando cada punto al centroide más cercano. El problema es elegir `k`: se usan codo, GAP y Silhouette.

```python
from sklearn.cluster import KMeans, AgglomerativeClustering
from sklearn.metrics import silhouette_score, silhouette_samples
from scipy.cluster.hierarchy import dendrogram, linkage

# Mismas variables estandarizadas que en PCA, Isomap y t-SNE
X_cluster = df_scaled[num_columns]
```

```python
# Ajustamos K-means para k entre 1 y 10 y guardamos cada modelo
Nc = range(1, 11)
# >> n_init=10: 10 arranques distintos y se queda con el mejor
kmeans = [KMeans(n_clusters=k, n_init=10, random_state=42).fit(X_cluster) for k in Nc]
# >> Inercia: suma de distancias al cuadrado al centroide
inertias = [modelo.inertia_ for modelo in kmeans]

plt.figure(figsize=(8, 3.5))
plt.plot(Nc, inertias, 'o-', color='steelblue')
plt.xlabel('Número de clusters (k)')
plt.ylabel('Inercia (RSS intra-cluster)')
plt.title('Gráfica de codo — K-means')
plt.xticks(Nc)
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 16: Gráfico del codo de K-means (inercia según k).', ha='center', va='top', fontsize=12)
plt.show()
```

### Gap Statistic

Compara la inercia real con la que se obtiene sobre datos al azar (sin grupos). Cuanto mayor la diferencia, más estructura real hay.

```python
def calculate_intra_cluster_dispersion(X, k):
    kmeans = KMeans(n_clusters=k, n_init=10, random_state=42) # Aplica K-means
    kmeans.fit(X)
    return kmeans.inertia_ # Retorna la suma de distancias al centroide


gaps = []
sk = []
max_k = 10
np.random.seed(42)

# Calcula el Gap Statistic para determinar el número óptimo de clusters

# >> Para cada k: inercia real vs. promedio de 10 conjuntos aleatorios
for k in range(1, max_k + 1):
    # Calculo la inercia real sobre mis datos reales
    real_inertia = calculate_intra_cluster_dispersion(X_cluster, k)
    #Calculo la inercia de datos aleatorios dentro del rango de cada variable (los datos están estandarizados)
    inertia_list = []
    for _ in range(10):
      # >> Datos uniformes entre el mínimo y máximo de cada variable
      random_data = np.random.uniform(X_cluster.min(), X_cluster.max(), size=X_cluster.shape)
      intra_cluster_dispersion = calculate_intra_cluster_dispersion(random_data, k)
      inertia_list.append(intra_cluster_dispersion)

    reference_inertia = np.mean(inertia_list)

    #Aplico la funcion de gap
    # >> gap = log(inercia al azar) - log(inercia real)
    gap = np.log(reference_inertia) - np.log(real_inertia)
    gaps.append(gap)
    #Desvío de la referencia, para comparar valores de gap cercanos
    # >> Margen de error del gap
    sk.append(np.std(np.log(inertia_list)) * np.sqrt(1 + 1 / 10))

#se selecciona el valor de k (número de clusters) que maximiza el Gap Statistic.
optimal_k = np.argmax(gaps) + 1
#menor k tal que Gap(k) >= Gap(k+1) - s(k+1)
# >> Primer k que no es superado de forma significativa por k+1
optimal_k_gap = next(k for k in range(1, max_k) if gaps[k - 1] >= gaps[k] - sk[k])

print("Número óptimo de clusters según el máximo del Gap Statistic:", optimal_k)
print("Número óptimo de clusters según Gap(k) >= Gap(k+1) - s(k+1):", optimal_k_gap)

print(pd.DataFrame({'Gap': gaps, 's(k)': sk}, index=range(1, max_k + 1)).round(3).T)

plt.figure(figsize=(8, 3))
plt.errorbar(range(1, max_k + 1), gaps, yerr=sk, marker='o', capsize=3)
plt.axvline(optimal_k_gap, color='red', linestyle='--', alpha=0.6, label=f'k óptimo (GAP) = {optimal_k_gap}')
plt.xlabel('Número de Clusters (k)')
plt.ylabel('Gap Statistic')
plt.title('Gap Statistic para determinar el número de clusters')
plt.legend()
plt.grid()
plt.figtext(0.5, -0.12, 'Figura 17: Gap Statistic de K-means según k.', ha='center', va='top', fontsize=12)
plt.show()
```

**Output** (del notebook, resumido):

```text
máximo del Gap: 7
criterio Gap(k) >= Gap(k+1) - s(k+1): 5
```

### Silhouette

Para cada punto compara la distancia a su grupo con la distancia al grupo vecino. Va de -1 a 1.

```python
def calculate_silhouette(X_scaled, k):
    kmeans = KMeans(n_clusters=k, n_init=10, random_state=42)
    kmeans.fit(X_scaled)
    labels = kmeans.labels_
    silhouette_avg = silhouette_score(X_scaled, labels)  # Calcula el coeficiente de Silhouette
    sample_silhouette_values = silhouette_samples(X_scaled, labels)
    return silhouette_avg, sample_silhouette_values

max_k = 10

# >> Arranca en k=2: con un solo grupo no está definido
silhouette_scores = []
for k in range(2, max_k + 1):
    silhouette_avg, _ = calculate_silhouette(X_cluster, k)
    silhouette_scores.append(silhouette_avg)

# >> +2 porque la posición 0 de la lista corresponde a k=2
optimal_k_sil = np.argmax(silhouette_scores) + 2
print("k óptimo según Silhouette:", optimal_k_sil)
print(pd.Series(silhouette_scores, index=range(2, max_k + 1), name='Silhouette').round(3).to_frame().T)

plt.figure(figsize=(8, 3.5))
plt.plot(range(2, max_k + 1), silhouette_scores, 'o-', color='steelblue')
plt.axvline(optimal_k_sil, color='red', linestyle='--', alpha=0.6, label=f'k óptimo (Silhouette) = {optimal_k_sil}')
plt.xlabel('Número de clusters (k)')
plt.ylabel('Coeficiente de Silhouette')
plt.title('Silhouette — K-means')
plt.xticks(range(2, max_k + 1))
plt.legend()
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 18: Coeficiente de Silhouette de K-means según k.', ha='center', va='top', fontsize=12)
plt.show()
```

**Output** (del notebook, resumido):

```text
k óptimo: 2
  2: 0.533   3: 0.445   4: 0.399   5: 0.377
```

```python
# Comparamos los clusters con la especie y el sexo (no se usaron para entrenar)
for k in [2, 3, 5]:
    # >> Tabla cruzada: cuántos de cada especie y sexo cayeron en cada cluster
    display(pd.crosstab(kmeans[k - 1].labels_, [df_scaled['Especie'], df_scaled['Sexo']],
                        rownames=[f'Cluster (k={k})']))
```

**Output** (del notebook, resumido):

```text
k=5        Adelie F/M   Chinstrap F/M   Gentoo F/M
cluster 0     4 / 58        0 / 0          0 / 0
cluster 1     0 / 0         0 / 0          2 / 56
cluster 2    75 / 14        6 / 0          0 / 0
cluster 3     0 / 0         0 / 0         56 / 10
cluster 4     0 / 2        28 / 34         0 / 0
```

Con `k=5` los grupos extra separan **machos y hembras** de Adelie y Gentoo.

```python
# Modelo final con k=5. Graficamos con df (unidades originales) para leer los ejes en mm y g
# >> Modelo final; se grafica en unidades originales para poder leerlo
kmeans_final = KMeans(n_clusters=5, n_init=10, random_state=42).fit(X_cluster)
df_kmeans = df[num_columns].copy()
df_kmeans['Cluster'] = kmeans_final.labels_

fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')
for cluster, color in zip(range(5), sns.color_palette('Set2', 5)):
    subset = df_kmeans[df_kmeans['Cluster'] == cluster]
    ax.scatter(subset['Longitud Culmen (mm)'], subset['Longitud Aleta (mm)'], subset['Masa corporal (g)'],
               label=f'Cluster {cluster}', color=color, s=40, alpha=0.8)
ax.set_xlabel('Longitud Culmen (mm)')
ax.set_ylabel('Longitud Aleta (mm)')
ax.set_zlabel('Masa corporal (g)')
ax.set_title('K-means (k=5) sobre tres atributos')
ax.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.figtext(0.5, -0.01, 'Figura 19: Clusters de K-means (k=5) sobre tres atributos originales.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
# Mínimo, mediana y máximo de cada variable por cluster, en unidades originales
# >> agg calcula varias estadísticas a la vez; .T transpone la tabla
df_kmeans.groupby('Cluster').agg(['min', 'median', 'max']).T
```

## 6. Clustering jerárquico (Ward)

**Para qué:** une de a pares los grupos más parecidos hasta que queda uno. Ward elige la unión que menos aumenta la dispersión interna. El dendrograma muestra esa historia.

```python
# Clustering jerárquico aglomerativo con enlace de Ward
# >> Z guarda cada unión: qué se unió, a qué distancia y con cuántos puntos
Z = linkage(X_cluster, 'ward')

plt.figure(figsize=(10, 4))
# >> truncate_mode='lastp' muestra solo las últimas 20 uniones
dendrogram(Z, truncate_mode='lastp', p=20, show_leaf_counts=True, show_contracted=True)
plt.xlabel('Número de puntos en el nodo')
plt.ylabel('Distancia (Ward)')
plt.title('Dendrograma truncado (últimas 20 uniones)')
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 20: Dendrograma truncado del clustering jerárquico (Ward).', ha='center', va='top', fontsize=12)
plt.show()

# Distancia de las últimas uniones: el salto entre k y k-1 clusters
# >> Un salto grande de distancia indica un buen lugar para cortar
for k in range(2, 9):
    print(f"de {k} a {k - 1} clusters: distancia de unión {Z[-(k - 1), 2]:.2f}")
```

**Output** (del notebook, resumido):

```text
de 2 a 1: 40.27 | de 3 a 2: 18.44 | de 5 a 4: 12.34 | de 6 a 5: 6.75
```

```python
def calculate_silhouette(X_scaled, k, linkage='ward'):
    # >> Mismo cálculo que en K-means, cambiando el algoritmo
    clustering = AgglomerativeClustering(n_clusters=k, linkage=linkage)
    labels = clustering.fit_predict(X_scaled)
    silhouette_avg = silhouette_score(X_scaled, labels)
    sample_silhouette_values = silhouette_samples(X_scaled, labels)
    return silhouette_avg, sample_silhouette_values

silhouette_scores_jer = []
for k in range(2, max_k + 1):
    silhouette_avg, _ = calculate_silhouette(X_cluster, k)
    silhouette_scores_jer.append(silhouette_avg)

optimal_k_sil_jer = np.argmax(silhouette_scores_jer) + 2
print("k óptimo según Silhouette:", optimal_k_sil_jer)
print(pd.Series(silhouette_scores_jer, index=range(2, max_k + 1), name='Silhouette').round(3).to_frame().T)

plt.figure(figsize=(8, 3.5))
plt.plot(range(2, max_k + 1), silhouette_scores_jer, 'o-', color='steelblue')
plt.axvline(optimal_k_sil_jer, color='red', linestyle='--', alpha=0.6, label=f'k óptimo (Silhouette) = {optimal_k_sil_jer}')
plt.xlabel('Número de clusters (k)')
plt.ylabel('Coeficiente de Silhouette')
plt.title('Silhouette — Clustering jerárquico (Ward)')
plt.xticks(range(2, max_k + 1))
plt.legend()
plt.tight_layout()
plt.figtext(0.5, -0.01, 'Figura 21: Coeficiente de Silhouette del clustering jerárquico según k.', ha='center', va='top', fontsize=12)
plt.show()
```

```python
def calculate_intra_cluster_dispersion(X, k, linkage='ward'):
    clustering = AgglomerativeClustering(n_clusters=k, linkage=linkage)
    labels = clustering.fit_predict(X)

    # Convert X to a NumPy array for integer-based indexing
    X_np = X.to_numpy() if isinstance(X, pd.DataFrame) else X

    # Calcula los centroides de los clústeres como la media de los puntos dentro de cada clúster
    # >> AgglomerativeClustering no da inercia: se calculan los centroides a mano
    centroids = np.array([np.mean(X_np[labels == i], axis=0) for i in range(k)])

    # Calcula la dispersión intraclúster sumando las distancias al cuadrado entre los puntos y sus centroides
    # np.linalg.norm calcula la norma (distancia euclidiana) entre los puntos y el centroide correspondiente
    # >> Suma de distancias al cuadrado de cada punto a su centroide
    intra_cluster_dispersion = np.sum(np.linalg.norm(X_np - centroids[labels], axis=1)**2)
    return intra_cluster_dispersion

gaps = []
sk = []
max_k = 10
np.random.seed(42)
for k in range(1, max_k + 1):
    # Calcula la dispersión intraclúster en los datos reales para 'k' clústeres
    real_inertia = calculate_intra_cluster_dispersion(X_cluster, k, linkage='ward')

    inertia_list = []
    for _ in range(10):
      random_data = np.random.uniform(X_cluster.min(), X_cluster.max(), size=X_cluster.shape)
      intra_cluster_dispersion = calculate_intra_cluster_dispersion(random_data, k)
      inertia_list.append(intra_cluster_dispersion)

    reference_inertia = np.mean(inertia_list)

    gap = np.log(reference_inertia) - np.log(real_inertia)
    gaps.append(gap)
    sk.append(np.std(np.log(inertia_list)) * np.sqrt(1 + 1 / 10))

optimal_k = np.argmax(gaps) + 1
optimal_k_gap = next(k for k in range(1, max_k) if gaps[k - 1] >= gaps[k] - sk[k])

print("Número óptimo de clusters según el máximo del Gap Statistic:", optimal_k)
print("Número óptimo de clusters según Gap(k) >= Gap(k+1) - s(k+1):", optimal_k_gap)

print(pd.DataFrame({'Gap': gaps, 's(k)': sk}, index=range(1, max_k + 1)).round(3).T)

plt.figure(figsize=(8, 3))
plt.errorbar(range(1, max_k + 1), gaps, yerr=sk, marker='o', capsize=3)
plt.axvline(optimal_k_gap, color='red', linestyle='--', alpha=0.6, label=f'k óptimo (GAP) = {optimal_k_gap}')
plt.xlabel('Número de Clusters (k)')
plt.ylabel('Gap Statistic')
plt.title('Gap Statistic para determinar el número óptimo de clusters (Clustering Jerárquico)')
plt.legend()
plt.grid()
plt.figtext(0.5, -0.12, 'Figura 22: Gap Statistic del clustering jerárquico según k.', ha='center', va='top', fontsize=12)
plt.show()
```

**Output** (del notebook, resumido):

```text
máximo del Gap: 10
criterio con margen de error: 5
```

```python
# Modelo final con k=5, comparado con especie y sexo y con los clusters de K-means
jerarquico_final = AgglomerativeClustering(n_clusters=5, linkage='ward').fit_predict(X_cluster)
display(pd.crosstab(jerarquico_final, [df_scaled['Especie'], df_scaled['Sexo']], rownames=['Cluster jerárquico (k=5)']))
# >> Cruza ambos métodos para ver cuánto coinciden (los números de cluster no tienen por qué ser iguales)
display(pd.crosstab(jerarquico_final, kmeans_final.labels_, rownames=['Cluster jerárquico'], colnames=['Cluster K-means']))
```

## Conclusiones del TP1
- Gentoo queda aislado en todas las técnicas; Adelie y Chinstrap se superponen en parte.
- Silhouette prefiere `k=2` y GAP `k=5`: ninguno recupera exactamente las 3 especies.
- K-means y jerárquico con `k=5` coinciden en 315 de 345 observaciones (91%).

## Puntos para revisar antes de la defensa
- **Imputar `Sexo` usando la especie** usa la variable objetivo para completar datos. Acá no afecta a PCA ni al clustering porque `Sexo` no entra al entrenamiento, pero conviene poder explicarlo.
- **`Sexo_cod` y `Especie_cod`** se crean, pero los modelos usan solo las 4 variables numéricas.

---
<a id="tp2"></a>
# TP2: árboles de decisión, Naive Bayes y k-NN

Dos problemas: **Parte A**, regresión (predecir `Profit` de 1000 empresas). **Parte B**, clasificación (predecir `Droga` de 200 pacientes).

**Flujo:** EDA → limpieza → split train/test (80/20 y 70/30) → preprocesar ajustando solo con train → buscar hiperparámetros con validación cruzada → evaluar en test → comparar.

| Librería / herramienta | Para qué se usa |
|---|---|
| `train_test_split` | Reservar datos que el modelo no ve, para medir de forma honesta |
| `GridSearchCV` | Probar todas las combinaciones de hiperparámetros con validación cruzada |
| `cross_val_score` | Validación cruzada de un modelo puntual |
| `ColumnTransformer` | Aplicar transformaciones distintas a columnas distintas |
| `make_pipeline` | Encadenar pasos (transformar → modelar) como un solo objeto |
| `OneHotEncoder` | Categorías sin orden (State) → una columna 0/1 por categoría |
| `OrdinalEncoder` | Categorías con orden (BP: Bajo < Normal < Alto) → 0, 1, 2 |
| `StandardScaler` | Igualar escalas |
| `Winsorizer` (feature-engine) | Recortar valores extremos al límite IQR en lugar de borrar filas |
| `KBinsDiscretizer` | Convertir un número en intervalos |
| `DecisionTreeRegressor/Classifier`, `plot_tree` | Árboles y su dibujo |
| `GaussianNB`, `MultinomialNB` | Naive Bayes para variables continuas / discretas |
| `KNeighborsClassifier` | Clasificar según los k ejemplos más cercanos |
| `sklearn.metrics` | Medir el error y el desempeño |

## Preparación común

```python
# Instalo feature-engine para usar Winsorizer (en Colab no viene instalada)
!pip install feature-engine
```

```python
# Importo las librerías y fijo la semilla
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

# >> Semilla fija: mismas particiones y resultados en cada ejecución
SEED = 63  # random_state de todas las particiones y modelos


# Defino una función que agrega "Figura n" debajo del gráfico
# >> Funciones auxiliares para no repetir código de gráficos y tablas
def numerar(n):
    plt.tight_layout(rect=(0, 0.04, 1, 1))
    plt.figtext(0.5, 0.01, f"Figura {n}", ha="center", va="bottom")


# Defino una función que dibuja una matriz de correlación como mapa de calor, con título y número de figura
def plot_correlation_heatmap(corr, title, n):
    ax = sns.heatmap(corr, vmin=-1, vmax=1, center=0,
                     cmap=sns.diverging_palette(20, 220, n=200),
                     square=True, annot=True, annot_kws={'size': 8})
    ax.set_xticklabels(ax.get_xticklabels(), rotation=45, horizontalalignment='right')
    plt.title(title)
    numerar(n)
    plt.show()


# Defino una función que arma una fila de la tabla de resultados (Precision macro, Recall macro y Accuracy)
# >> Cada modelo genera un diccionario; juntos forman la tabla comparativa
def fila(particion, modelo, y, pred):
    return {"Partición": particion, "Modelo": modelo,
            "Precision macro": precision_score(y, pred, average="macro", zero_division=0),
            "Recall macro": recall_score(y, pred, average="macro", zero_division=0),
            "Accuracy": accuracy_score(y, pred)}


# Defino una función que dibuja una matriz de confusión por partición con los test de part_B (preds = {partición: predicciones})
def plot_cms(preds, titulo, n):
    fig, axes = plt.subplots(1, len(preds), figsize=(5.5 * len(preds), 4.8))
    for ax, (nombre, pred) in zip(axes, preds.items()):
        ConfusionMatrixDisplay.from_predictions(part_B[nombre][3], pred, ax=ax, cmap="Blues", colorbar=False)
        ax.set_title(f"partición {nombre}")
    plt.suptitle(titulo)
    numerar(n)
    plt.show()
```

"Macro" calcula la métrica por clase y promedia sin ponderar: las clases chicas pesan igual que las grandes.

## Parte A: regresión

### Actividad 1: preparación

```python
# Leo el archivo y miro la estructura
df = pd.read_csv("1000_Companies.csv")
display(df.head())
df.info()
```

```python
# Reviso nulos, duplicados, ceros y categorías
print("Columnas con nulos:", df.isna().any().sum())
# >> duplicated marca las repeticiones; keep=False muestra todas las copias
print("Filas duplicadas:", df.duplicated().sum())
display(df[df.duplicated(keep=False)])
print("\nCeros por columna numérica:")
print((df.select_dtypes("number") == 0).sum().to_string())
print("\nState:")
print(df["State"].value_counts().to_string())
df.describe()
```

**Output** (del notebook, resumido):

```text
nulos: 0 | duplicadas: 1 (filas 335 y 755)
Ceros: RyD_Spend 2, MarketingSpend 3
```

```python
# Grafico la distribución de las variables numéricas
num_cols = ["RyD_Spend", "Administration", "MarketingSpend", "Profit"]
fig, axes = plt.subplots(2, 2, figsize=(11, 7))
for col, ax in zip(num_cols, axes.flatten()):
    sns.histplot(data=df, x=col, kde=True, edgecolor="black", linewidth=0.5, ax=ax)
plt.suptitle("Distribución de las variables numéricas")
numerar(1)
plt.show()
```

```python
# Grafico la matriz de correlación
plot_correlation_heatmap(df[num_cols].corr(), "Correlación de Pearson (datos originales)", 2)
```

```python
# Grafico los boxplots y cuento los atípicos por IQR
fig, axes = plt.subplots(1, 4, figsize=(14, 4))
for col, ax in zip(num_cols, axes):
    sns.boxplot(y=df[col], ax=ax)
plt.suptitle("Boxplots de las variables numéricas")
numerar(3)
plt.show()

for col in num_cols:
    # >> Misma regla IQR del TP1
    q1, q3 = df[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    low, up = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    n = ((df[col] < low) | (df[col] > up)).sum()
    print(f"{col}: {n} atípicos ({n / len(df) * 100:.1f}%), límites [{low:.0f}, {up:.0f}]")
```

**Output** (del notebook, resumido):

```text
Administration: 22 atípicos (2.2%)   Profit: 3 (0.3%)
```

No se borran todos los atípicos: primero se mira si siguen el patrón del resto.

```python
# Busco las filas con Profit fuera del límite IQR
q1, q3 = df["Profit"].quantile([0.25, 0.75])
# >> Filas con Profit fuera de rango
anomalas = df[(df["Profit"] > q3 + 1.5 * (q3 - q1)) | (df["Profit"] < q1 - 1.5 * (q3 - q1))]
display(anomalas)

# Reviso si los atípicos de Administration siguen el comportamiento del resto antes de borrar
qa1, qa3 = df["Administration"].quantile([0.25, 0.75])
# >> Atípicos de Administration que NO son esas 3 filas
adm = df[((df["Administration"] > qa3 + 1.5 * (qa3 - qa1)) | (df["Administration"] < qa1 - 1.5 * (qa3 - qa1)))
         & ~df.index.isin(anomalas.index)]
print(f"Atípicos de Administration fuera de las 3 filas anómalas: {len(adm)}, índice máximo {adm.index.max()}")
print("Profit de esas filas:", adm["Profit"].min().round(0), "a", adm["Profit"].max().round(0))

# Grafico Profit vs RyD_Spend marcando las filas anómalas
fig, ax = plt.subplots(figsize=(7, 5))
sns.scatterplot(data=df, x="RyD_Spend", y="Profit", s=15, ax=ax, label="Resto de filas")
sns.scatterplot(data=anomalas, x="RyD_Spend", y="Profit", color="red", s=80, ax=ax, label="Filas anómalas")
plt.title("Profit vs RyD_Spend con las filas anómalas")
numerar(4)
plt.show()
```

```python
# Elimino las 3 filas anómalas y la fila duplicada
# >> Se eliminan solo las 3 anómalas y el duplicado
df_clean = df.drop(index=anomalas.index).drop_duplicates()
print("Filas:", len(df), "->", len(df_clean))
print("Correlación de Pearson con Profit:")
print(pd.DataFrame({"original": df[num_cols].corr()["Profit"], "limpio": df_clean[num_cols].corr()["Profit"]}).round(3))
print("Máximos después de limpiar:")
print(df_clean[num_cols].max().to_string())
```

**Output** (del notebook, resumido):

```text
Filas: 1000 -> 996
Correlación RyD_Spend-Profit: 0.945 -> 0.999
```

```python
# Separo variable objetivo de datos y obtengo las dos particiones con random_state=63
# >> X = predictoras, y = objetivo
X = df_clean.drop(columns="Profit")
y = df_clean["Profit"]
particiones = {}
for nombre, ts in [("80/20", 0.2), ("70/30", 0.3)]:
    # >> Devuelve (Xtrain, Xtest, ytrain, ytest)
    particiones[nombre] = train_test_split(X, y, test_size=ts, random_state=SEED)
    print(nombre, "-> train:", len(particiones[nombre][0]), "| test:", len(particiones[nombre][1]))
```

**Output** (del notebook, resumido):

```text
80/20 -> train: 796 | test: 200
70/30 -> train: 697 | test: 299
```

```python
# Codifico State con OneHotEncoder y estandarizo las numéricas con StandardScaler, ajustando solo con train
num_X = ["RyD_Spend", "Administration", "MarketingSpend"]
# Pongo State primero: RyD_Spend y MarketingSpend casi empatan como corte y el orden de columnas decide el desempate
prep = ColumnTransformer([("cat", OneHotEncoder(sparse_output=False), ["State"]),
                          ("num", StandardScaler(), num_X)],
                         verbose_feature_names_out=False).set_output(transform="pandas")

# >> Regla central: fit solo con train; a test solo se le aplica transform.
# >> Si no, información del test se filtra al entrenamiento (data leakage)
datos = {}
for nombre, (Xtrn, Xtst, ytrn, ytst) in particiones.items():
    datos[nombre] = (prep.fit_transform(Xtrn), prep.transform(Xtst))   # fit solo con train

# Compruebo las columnas resultantes en la partición 80/20
Xtrn_std, Xtst_std = datos["80/20"]
display(Xtrn_std.head())
```

### Actividad 2: árbol de regresión

Un árbol hace preguntas del tipo `RyD_Spend <= x` y en cada hoja predice el promedio. Los hiperparámetros limitan su crecimiento para que no memorice.

```python
# Defino la grilla de hiperparámetros; elijo con el RMSE, la misma métrica que reporto en test
# Uso validación cruzada de 5 folds sobre train, porque el TP solo define train y test
# >> 3 x 3 x 3 = 27 combinaciones
param_grid = {"max_depth": [3, 5, 10],
              "min_samples_split": [2, 5, 10],
              "min_samples_leaf": [1, 5, 10]}

grids_A = {}
for nombre in particiones:
    Xtrn, ytrn = datos[nombre][0], particiones[nombre][2]
    # >> cv=5: train se divide en 5; se entrena con 4 y se valida con 1, rotando
    # >> El puntaje es RMSE negativo porque sklearn siempre maximiza
    grids_A[nombre] = GridSearchCV(DecisionTreeRegressor(random_state=SEED), param_grid, cv=5,
                                   scoring="neg_root_mean_squared_error").fit(Xtrn, ytrn)
    g = grids_A[nombre]
    res = pd.DataFrame(g.cv_results_)
    res["RMSE (CV)"] = -res["mean_test_score"]
    print(f"Partición {nombre}: mejor = {g.best_params_}, profundidad real = {g.best_estimator_.get_depth()}, "
          f"hojas = {g.best_estimator_.get_n_leaves()}")
    display(res.sort_values("RMSE (CV)")[["param_max_depth", "param_min_samples_split", "param_min_samples_leaf",
                                         "RMSE (CV)"]].head(8).round(0))
```

**Output** (del notebook, resumido):

```text
mejor = {max_depth: 10, min_samples_leaf: 5, min_samples_split: 2}
profundidad real = 8 | hojas = 130 (80/20), 106 (70/30)
```

```python
# Calculo MAE, MSE y RMSE sobre ambos conjuntos de test
preds_A, filas = {}, {}
for nombre, g in grids_A.items():
    ytst = particiones[nombre][3]
    preds_A[nombre] = g.predict(datos[nombre][1])   # predigo con el mejor árbol de GridSearchCV
    # >> MAE: error absoluto medio. MSE: penaliza más los errores grandes. RMSE: raíz del MSE, en unidades de Profit
    mse = mean_squared_error(ytst, preds_A[nombre])
    filas[nombre] = {"MAE": mean_absolute_error(ytst, preds_A[nombre]), "MSE": mse, "RMSE": np.sqrt(mse)}
tabla_A = pd.DataFrame(filas).T.rename_axis("Partición")
display(tabla_A.round(1))
```

**Output** (del notebook, resumido):

```text
            MAE         MSE    RMSE
80/20    1098.9  12222722.2  3496.1
70/30     942.6   8579615.4  2929.1
```

```python
# Grafico cada árbol con plot_tree hasta max_depth=3 para que se lea
for i, (nombre, g) in enumerate(grids_A.items(), 1):
    plt.figure(figsize=(22, 9))
    # >> max_depth=3 solo limita el dibujo, no el modelo
    plot_tree(g.best_estimator_, feature_names=list(datos[nombre][0].columns),
              filled=True, rounded=True, max_depth=3, fontsize=9)
    plt.title(f"Árbol de regresión, partición {nombre}, {g.best_params_} (se muestran 3 niveles)")
    numerar(4 + i)
    plt.show()
```

```python
# Armo una tabla con la importancia de cada variable en el mejor árbol de cada partición
for nombre, g in grids_A.items():
    print(f"Partición {nombre}")
    # >> Importancia: cuánto redujo el error cada variable; suman 1
    display(pd.DataFrame({"features": datos[nombre][0].columns,
                          "importances": g.best_estimator_.feature_importances_})
            .sort_values(by="importances", ascending=False).round(4))
```

**Output** (del notebook, resumido):

```text
RyD_Spend 0.9892 | MarketingSpend 0.0096 | Administration 0.0012 | State 0
```

```python
# Grafico los valores reales contra la predicción en test
fig, axes = plt.subplots(1, 2, figsize=(11, 4.5))
for ax, nombre in zip(axes, grids_A):
    ytst = particiones[nombre][3]
    ax.scatter(ytst, preds_A[nombre], s=12)
    # >> Diagonal roja = predicción perfecta
    ax.plot([ytst.min(), ytst.max()], [ytst.min(), ytst.max()], color="red")
    ax.set_title(f"Partición {nombre}")
    ax.set_xlabel("Profit real")
    ax.set_ylabel("Profit predicho")
plt.suptitle("Valores reales vs predicciones en test")
numerar(7)
plt.show()
```

## Parte B: clasificación

### Actividad 3: preparación

```python
# Leo el archivo y miro estructura, nulos, duplicados y descriptivas
dd = pd.read_csv("drugType.csv")
display(dd.head())
dd.info()
print("Columnas con nulos:", dd.isna().any().sum())
print("Filas duplicadas:", dd.duplicated().sum())
dd.describe()
```

```python
# Miro el balance de la variable objetivo Droga
# >> Revisar el balance define qué métricas usar
cantidad = dd["Droga"].value_counts()
balance = pd.DataFrame({"Cantidad": cantidad, "Porcentaje": (cantidad / len(dd) * 100).round(1)})
display(balance)
print("Razón clase mayoritaria / minoritaria:", round(cantidad.max() / cantidad.min(), 2))

orden = sorted(dd["Droga"].unique())
ax = sns.countplot(data=dd, x="Droga", order=orden)
ax.bar_label(ax.containers[0])
plt.title("Distribución de la variable objetivo Droga")
numerar(8)
plt.show()
```

**Output** (del notebook, resumido):

```text
DrogaY 45.5% | DrogaX 27.0% | DrogaA 11.5% | DrogaC 8.0% | DrogaB 8.0%
razón mayoritaria/minoritaria: 5.69
```

```python
# Separo variable objetivo de datos y obtengo las dos particiones estratificadas
Xd = dd.drop(columns="Droga")
yd = dd["Droga"]
part_B = {}
for nombre, ts in [("80/20", 0.2), ("70/30", 0.3)]:
    # >> stratify mantiene las proporciones de cada clase en train y test
    part_B[nombre] = train_test_split(Xd, yd, test_size=ts, random_state=SEED, stratify=yd)
conteo = pd.concat({f"{n} {c}": pd.Series(part_B[n][i]).value_counts()
                    for n in part_B for c, i in [("train", 2), ("test", 3)]}, axis=1)
display(conteo)

# >> Mirar el test al explorar sesgaría las decisiones
# Trabajo el EDA con el train de la partición 80/20
Xtrn, Xtst, ytrn, ytst = part_B["80/20"]
train = pd.concat([Xtrn, ytrn], axis=1)
```

```python
# Grafico la distribución de cada variable predictora en train
ordenes = {"Sexo": ["F", "M"], "BP": ["Bajo", "Normal", "Alto"], "Colesterol": ["Normal", "Alto"]}
fig, axes = plt.subplots(1, 5, figsize=(20, 4))
for col, ax in zip(["Edad", "Na_a_K"], axes[:2]):
    sns.histplot(data=train, x=col, kde=True, edgecolor="black", linewidth=0.5, ax=ax)
for (col, orden_c), ax in zip(ordenes.items(), axes[2:]):
    sns.countplot(data=train, x=col, order=orden_c, hue=col, hue_order=orden_c, palette="Set2", legend=False, ax=ax)
    for barras in ax.containers:
        ax.bar_label(barras, padding=2)
    ax.margins(y=0.12)
plt.suptitle("Distribución de las variables predictoras (train)")
numerar(9)
plt.show()
```

```python
# Grafico Edad y Na_a_K según el tipo de droga y cuento categorías por droga, en train
fig, axes = plt.subplots(1, 2, figsize=(12, 4.5))
for col, ax in zip(["Edad", "Na_a_K"], axes):
    sns.boxplot(data=train, x="Droga", y=col, order=orden, hue="Droga", hue_order=orden, palette="Set2", legend=False, ax=ax)
plt.suptitle("Edad y Na_a_K según el tipo de droga (train)")
numerar(10)
plt.show()

print(train.groupby("Droga")[["Edad", "Na_a_K"]].agg(["min", "max"]).round(2), "\n")
# >> Categoría contra droga: muestra reglas casi directas
print(pd.crosstab(train["BP"], train["Droga"]), "\n")
print(pd.crosstab(train["Colesterol"], train["Droga"]), "\n")
print(pd.crosstab(train["Sexo"], train["Droga"]))
```

Hallazgo (en train 80/20): todos los casos de `DrogaY` tienen `Na_a_K` ≥ 15.02, y las demás clases quedan por debajo de 14.64.

```python
# Codifico las variables ordinales y calculo la correlación de Spearman en train
cat_cols = ["Sexo", "BP", "Colesterol"]
categorias = [["F", "M"], ["Bajo", "Normal", "Alto"], ["Normal", "Alto"]]  # orden natural de BP y Colesterol
dd_cod = Xtrn.copy()
# >> categories fija el orden real (Bajo < Normal < Alto), no el alfabético
dd_cod[cat_cols] = OrdinalEncoder(categories=categorias).fit_transform(dd_cod[cat_cols])
plot_correlation_heatmap(dd_cod.corr(method="spearman"), "Correlación de Spearman entre variables predictoras (train)", 11)
```

```python
# Cuento los atípicos por IQR en train y miro a qué clase pertenecen
for col in ["Edad", "Na_a_K"]:
    q1, q3 = train[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    mask = (train[col] < q1 - 1.5 * iqr) | (train[col] > q3 + 1.5 * iqr)
    print(f"{col}: {mask.sum()} atípicos ({mask.mean() * 100:.1f}%)")
    if mask.sum():
        print("  Clases de los atípicos:", train.loc[mask, "Droga"].value_counts().to_dict())
```

**Output** (del notebook, resumido):

```text
Edad: 0 atípicos | Na_a_K: 6 (3.8%), todos de DrogaY
```

Esos extremos son justamente la señal de `DrogaY`, por eso hay **dos preprocesamientos**: uno para el árbol (sin recortar ni escalar, no lo necesita) y otro para GaussianNB y k-NN.

```python
# Winsorizo Edad y Na_a_K, codifico con OrdinalEncoder y estandarizo, ajustando solo con train (para GaussianNB y k-NN)
# >> Categóricas -> ordinal | numéricas -> winsorizar y luego estandarizar
prep_B = ColumnTransformer([("cat", OrdinalEncoder(categories=categorias), cat_cols),
                            ("num", make_pipeline(Winsorizer(capping_method="iqr", tail="both", fold=1.5), StandardScaler()),
                             ["Edad", "Na_a_K"])],
                           verbose_feature_names_out=False).set_output(transform="pandas")
datos_B = {}
for nombre, (Xtrn, Xtst, ytrn, ytst) in part_B.items():
    datos_B[nombre] = (prep_B.fit_transform(Xtrn), prep_B.transform(Xtst))   # fit solo con train
display(datos_B["80/20"][0].head())

# Para el árbol solo codifico Sexo, BP y Colesterol: Edad y Na_a_K quedan en su escala original
# >> remainder='passthrough' deja Edad y Na_a_K sin cambios
prep_arbol = ColumnTransformer([("cat", OrdinalEncoder(categories=categorias), cat_cols)],
                               remainder="passthrough", verbose_feature_names_out=False).set_output(transform="pandas")
datos_arbol = {}
for nombre, (Xtrn, Xtst, ytrn, ytst) in part_B.items():
    datos_arbol[nombre] = (prep_arbol.fit_transform(Xtrn), prep_arbol.transform(Xtst))   # fit solo con train
datos_arbol["80/20"][0].head()
```

**Ejemplo de winsorizar:** si el límite superior IQR es 30, un valor 38 pasa a valer 30; la fila se conserva.

### Actividad 4: árbol de clasificación y poda

```python
# Busco los hiperparámetros del árbol con GridSearchCV, con Edad y Na_a_K sin escalar
param_grid_B = {"max_depth": [2, 3, 4, 5, None],
                "min_samples_leaf": [1, 2, 5],
                "min_samples_split": [2, 5, 10]}
grid_arbol = {}
for nombre, (Xtrn, Xtst) in datos_arbol.items():
    ytrn = part_B[nombre][2]
    # >> f1_macro combina precision y recall, dando igual peso a cada clase
    g = GridSearchCV(DecisionTreeClassifier(random_state=SEED), param_grid_B, cv=5, scoring="f1_macro").fit(Xtrn, ytrn)
    grid_arbol[nombre] = g
    results = pd.DataFrame(g.cv_results_)
    print(f"Partición {nombre}: mejor = {g.best_params_}, F1 macro CV = {g.best_score_:.3f}, hojas = {g.best_estimator_.get_n_leaves()}, "
          f"configuraciones empatadas en el primer lugar = {(results['rank_test_score'] == 1).sum()} de {len(results)}")
    display(results.groupby("param_max_depth", dropna=False)["mean_test_score"].max().rename("mejor F1 macro CV").round(3).to_frame())
```

**Output** (del notebook, resumido):

```text
mejor = {max_depth: 4, min_samples_leaf: 1, min_samples_split: 2}
F1 CV = 0.977 (80/20), 0.965 (70/30) | 6 hojas | 27 de 45 configuraciones empatadas
```

**Post-poda:** `ccp_alpha` penaliza cada hoja. Cuanto más alto, más chico el árbol.

```python
# Calculo el F1 de validación para cada ccp_alpha de la secuencia de poda
alpha_sel = {}
for nombre, (Xtrn, Xtst) in datos_arbol.items():
    ytrn = part_B[nombre][2]
    params = grid_arbol[nombre].best_params_
    # >> sklearn calcula los valores de alpha en los que el árbol cambia
    alphas = DecisionTreeClassifier(random_state=SEED, **params).cost_complexity_pruning_path(Xtrn, ytrn).ccp_alphas
    filas = []
    for a in alphas:
        arbol = DecisionTreeClassifier(random_state=SEED, **params, ccp_alpha=a)
        f1_cv = cross_val_score(arbol, Xtrn, ytrn, cv=5, scoring="f1_macro").mean()
        filas.append({"ccp_alpha": a, "F1 macro CV": f1_cv, "hojas": arbol.fit(Xtrn, ytrn).get_n_leaves()})
    tabla = pd.DataFrame(filas)
    mejores = tabla[tabla["F1 macro CV"] == tabla["F1 macro CV"].max()]
    # >> En empate gana el árbol más simple
    alpha_sel[nombre] = mejores["ccp_alpha"].max()   # si hay empate, elijo el alpha más grande (árbol más simple)
    print(f"Partición {nombre}: ccp_alpha elegido = {alpha_sel[nombre]:.4f}")
    display(tabla.round(4))
```

**Output** (del notebook, resumido):

```text
ccp_alpha  F1 CV   hojas   (80/20)
0.0000     0.9770  6
0.0624     0.8393  4
0.0944     0.5957  3
```

Podar empeora, así que se elige `ccp_alpha = 0`: el árbol ya era chico.

```python
# Grafico el árbol antes y después de la post-poda y calculo las métricas en ambos test
resultados = []      # guardo una fila por modelo y partición para las Actividades 4 a 7
pred_arbol = {}
for i, nombre in enumerate(part_B, 1):
    Xtrn, Xtst = datos_arbol[nombre]
    ytrn, ytst = part_B[nombre][2], part_B[nombre][3]
    params = grid_arbol[nombre].best_params_
    # >> Dos árboles para comparar antes y después
    antes = DecisionTreeClassifier(random_state=SEED, **params).fit(Xtrn, ytrn)
    despues = DecisionTreeClassifier(random_state=SEED, **params, ccp_alpha=alpha_sel[nombre]).fit(Xtrn, ytrn)
    fig, axes = plt.subplots(1, 2, figsize=(18, 6))
    for ax, arbol, titulo in zip(axes, [antes, despues], ["antes de la poda", "después de la poda"]):
        plot_tree(arbol, feature_names=list(Xtrn.columns), class_names=list(arbol.classes_), filled=True, rounded=True,
                  fontsize=8, ax=ax)
        ax.set_title(f"{titulo}: {arbol.get_n_leaves()} hojas, profundidad {arbol.get_depth()}")
    plt.suptitle(f"Árbol de clasificación, partición {nombre}, {params}, ccp_alpha = {alpha_sel[nombre]:.4f}")
    numerar(11 + i)
    plt.show()
    pred_arbol[nombre] = despues.predict(Xtst)
    resultados.append(fila(nombre, "Árbol antes de podar", ytst, antes.predict(Xtst)))
    resultados.append(fila(nombre, "Árbol podado", ytst, pred_arbol[nombre]))

display(pd.DataFrame(resultados).set_index(["Modelo", "Partición"]).round(3))
plot_cms(pred_arbol, "Matrices de confusión del árbol podado", 14)
```

**Output** (del notebook, resumido):

```text
Árbol (ambas particiones): Precision 1.0 | Recall 1.0 | Accuracy 1.0
```

```python
# Armo una tabla con la importancia de cada variable en el árbol podado de cada partición
for nombre, (Xtrn, Xtst) in datos_arbol.items():
    podado = DecisionTreeClassifier(random_state=SEED, **grid_arbol[nombre].best_params_,
                                    ccp_alpha=alpha_sel[nombre]).fit(Xtrn, part_B[nombre][2])
    print(f"Partición {nombre}")
    display(pd.DataFrame({"features": Xtrn.columns, "importances": podado.feature_importances_})
            .sort_values(by="importances", ascending=False).round(3))
```

**Output** (del notebook, resumido):

```text
            80/20   70/30
Na_a_K      0.476   0.479
BP          0.333   0.263
Edad        0.136   0.135
Colesterol  0.054   0.123
Sexo        0.000   0.000
```

### Actividad 5: Naive Bayes

Aplica Bayes suponiendo que las variables son independientes dentro de cada clase. Se prueban dos formas de tratar los números: discretizarlos (`MultinomialNB`) o suponer distribución normal (`GaussianNB`).

```python
# Defino el Naive Bayes discretizado: KBinsDiscretizer por cuantiles y MultinomialNB
# >> strategy='quantile': intervalos con cantidad similar de casos (equal-frequency)
def nb_discreto(bins):
    return make_pipeline(
        make_column_transformer(
            (KBinsDiscretizer(n_bins=bins, encode="onehot", strategy="quantile"), ["Edad", "Na_a_K"]),
            (OneHotEncoder(), ["Sexo", "BP", "Colesterol"])),
        MultinomialNB())

# Entreno los tres Naive Bayes y los evalúo en ambos test
etiquetas_nb = ["NB discreto, 3 intervalos", "NB discreto, 5 intervalos", "GaussianNB"]
mejor_nb = {}
fig, axes = plt.subplots(2, 3, figsize=(16, 9))
for fila_ax, nombre in zip(axes, part_B):
    Xtrn_raw, Xtst_raw, ytrn, ytst = part_B[nombre]
    Xtrn, Xtst = datos_B[nombre]
    modelos = [nb_discreto(3), nb_discreto(5), GaussianNB()]
    # >> El discreto recibe datos crudos (su pipeline transforma); GaussianNB, los preprocesados
    datos_nb = [(Xtrn_raw, Xtst_raw), (Xtrn_raw, Xtst_raw), (Xtrn, Xtst)]
    mejor_f1 = 0
    for ax, etiqueta, modelo, (Xa, Xb) in zip(fila_ax, etiquetas_nb, modelos, datos_nb):
        f1_cv = cross_val_score(modelo, Xa, ytrn, cv=5, scoring="f1_macro").mean()
        pred = modelo.fit(Xa, ytrn).predict(Xb)
        resultado = fila(nombre, etiqueta, ytst, pred)
        resultado["F1 macro CV (train)"] = f1_cv
        resultados.append(resultado)
        # >> El mejor se elige por validación en train, nunca mirando el test
        if f1_cv > mejor_f1:
            mejor_f1, mejor_nb[nombre] = f1_cv, etiqueta
        ConfusionMatrixDisplay.from_predictions(ytst, pred, ax=ax, cmap="Blues", colorbar=False)
        ax.set_title(f"{etiqueta}\npartición {nombre}")
    kb = modelos[1][0].named_transformers_["kbinsdiscretizer"]   # bordes de los intervalos del NB de 5 bins, para interpretar
    print(nombre, "bordes de los 5 intervalos (Edad, Na_a_K):", [np.round(b, 1).tolist() for b in kb.bin_edges_])
plt.suptitle("Matrices de confusión de Naive Bayes")
numerar(15)
plt.show()

tabla = pd.DataFrame(resultados)
display(tabla[tabla["Modelo"].isin(etiquetas_nb)].set_index(["Partición", "Modelo"]).round(3))
print("Mejor Naive Bayes por validación cruzada en train:", mejor_nb)
```

**Output** (del notebook, resumido):

```text
                 Accuracy test          F1 CV (train)
                 80/20    70/30         80/20   70/30
NB 3 intervalos  0.825    0.850         0.691   0.639
NB 5 intervalos  0.925    0.917         0.811   0.766
GaussianNB       0.850    0.850         0.813   0.843   <- elegido
```

### Actividad 6: k-NN

No aprende reglas: para clasificar busca los `k` pacientes más parecidos y votan. `euclidean` mide en línea recta; `manhattan` suma diferencias por variable.

```python
# Busco k y la métrica de k-NN con GridSearchCV sobre datos estandarizados
# Defino la grilla; el TP pide metric: euclidean o manhattan
param_grid_knn = {"n_neighbors": [1, 3, 5, 7, 9], "metric": ["euclidean", "manhattan"]}
grid_knn = {}
pred_knn = {}
for nombre in part_B:
    Xtrn, Xtst = datos_B[nombre]
    ytrn, ytst = part_B[nombre][2], part_B[nombre][3]
    # >> Usa datos escalados: sin eso una variable dominaría la distancia
    g = GridSearchCV(KNeighborsClassifier(), param_grid_knn, cv=5, scoring="f1_macro").fit(Xtrn, ytrn)
    grid_knn[nombre] = g
    pred_knn[nombre] = g.predict(Xtst)
    resultados.append(fila(nombre, "k-NN", ytst, pred_knn[nombre]))
    print(f"Partición {nombre}: mejor = {g.best_params_}, F1 macro CV = {g.best_score_:.3f}, "
          f"clase más chica en train = {ytrn.value_counts().min()}")
    results = pd.DataFrame(g.cv_results_)
    display(results.sort_values("rank_test_score")[["rank_test_score", "param_n_neighbors", "param_metric", "mean_test_score"]]
            .rename(columns={"mean_test_score": "F1 macro CV"}).round(3))
    # >> Precision, recall y F1 por cada droga
    print(classification_report(ytst, pred_knn[nombre]))
```

**Output** (del notebook, resumido):

```text
80/20: euclidean, k=1 | F1 CV 0.862
70/30: manhattan, k=9 | F1 CV 0.818
```

```python
# Muestro las métricas de k-NN y sus matrices de confusión
display(pd.DataFrame(resultados).query('Modelo == "k-NN"').set_index("Partición").dropna(axis=1).round(3))
plot_cms(pred_knn, "Matrices de confusión de k-NN", 16)
```

### Actividad 7: comparación

```python
# Armo la tabla comparativa con el mejor modelo de cada algoritmo
# Tabla comparativa: mejor modelo de cada algoritmo
tabla = pd.DataFrame(resultados)
comparacion = pd.DataFrame()
for nombre in part_B:
    # >> Un representante por algoritmo
    elegidos = ["Árbol podado", mejor_nb[nombre], "k-NN"]
    comparacion = pd.concat([comparacion, tabla[(tabla["Partición"] == nombre) & tabla["Modelo"].isin(elegidos)]])
display(comparacion.set_index(["Partición", "Modelo"])[["Precision macro", "Recall macro", "Accuracy"]].round(3))
```

**Output** (del notebook, resumido):

```text
                     Precision  Recall  Accuracy
80/20  Árbol           1.000    1.000    1.000
       GaussianNB      0.831    0.933    0.850
       k-NN            0.813    0.897    0.850
70/30  Árbol           1.000    1.000    1.000
       GaussianNB      0.808    0.933    0.850
       k-NN            0.935    0.930    0.917
```

**Elegido:** árbol de decisión, por métricas y porque sus reglas se leen.

## Puntos para revisar antes de la defensa
- **Leve fuga en la validación cruzada de GaussianNB y k-NN:** `Winsorizer` y `StandardScaler` se ajustan con todo train *antes* de la validación cruzada. El test queda limpio, pero los F1 de validación pueden estar algo optimistas. Se corrige metiendo `prep_B` y el modelo en un mismo pipeline dentro de `GridSearchCV`.
- **Las filas anómalas de la Parte A** se detectan y borran antes del split. Hay que poder justificar que son errores y no casos reales.
- **Accuracy 1.0:** es esperable si las clases se separan con reglas simples, pero los test son chicos (40 y 60 pacientes).
- **NB de 5 intervalos** rinde mejor en test, aunque se elige GaussianNB. Es correcto: elegir mirando el test sería trampa.

---
<a id="tp3"></a>
# TP3: SVM y Random Forest (recomendación de cultivos)

**Problema:** predecir cuál de 10 cultivos conviene a partir de 16 variables de suelo y clima (50004 filas).

**Flujo:** cargar → EDA → limpiar → codificar → validación cruzada estratificada → SVM lineal → SVM RBF → Random Forest → comparar.

| Librería / herramienta | Para qué se usa |
|---|---|
| `LabelEncoder` | Nombres de cultivos → enteros 0 a 9 |
| `StandardScaler` + `make_pipeline` | Escalar dentro de cada fold (SVM depende de distancias) |
| `StratifiedKFold` | Dividir en 5 partes con la misma proporción de clases |
| `GridSearchCV` | Probar combinaciones y elegir una |
| `SVC` | SVM: busca la frontera con mayor margen entre clases |
| `RandomForestClassifier` | Muchos árboles sobre muestras distintas que votan |
| `confusion_matrix`, `ConfusionMatrixDisplay` | Ver qué cultivos se confunden entre sí |

## 1. Preparación de datos

```python
# Importo las librerías y fijo la semilla
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import GridSearchCV, StratifiedKFold
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix, ConfusionMatrixDisplay

SEED = 13  # random_state de todas las particiones, validaciones cruzadas y modelos


# Defino una función que agrega "Figura n" debajo del gráfico
def numerar(n):
    plt.tight_layout(rect=(0, 0.04, 1, 1))
    plt.figtext(0.5, 0.01, f"Figura {n}", ha="center", va="bottom")
```

```python
# Leo el CSV con ";" como separador y "," como decimal
# >> Formato regional: ";" separa columnas y "," marca decimales
df = pd.read_csv("crop_recommendation_geo.csv", sep=";", decimal=",")
display(df.head())
df.info()
```

```python
# Reviso nulos, duplicados, descriptivas y asimetría de las variables predictoras
num_cols = df.columns.drop("clase")
print("Columnas con nulos:", df.isna().any().sum())
print("Valores nulos por columna:")
print(df.isna().sum()[df.isna().sum() > 0].to_string())
print("Filas duplicadas:", df.duplicated().sum())
print("\nAsimetría de cada variable:")
# >> Asimetría: 0 = simétrica; positiva = cola larga a la derecha
print(df[num_cols].skew().round(2).to_string())
df.describe().T.round(2)
```

**Output** (del notebook, resumido):

```text
nulos: ph 1, cec 1, humedad 1 | duplicadas: 198
asimetría: soc 4.74, P 3.90, N 1.78
```

```python
# Grafico la distribución de cada variable predictora
fig, axes = plt.subplots(4, 4, figsize=(16, 12))
for i, col in enumerate(num_cols):
    sns.histplot(data=df, x=col, kde=True, element="step", ax=axes.flatten()[i])
plt.suptitle("Distribución de las variables predictoras")
numerar(1)
plt.show()
```

```python
# Miro el balance de la variable objetivo clase
cantidad = df["clase"].value_counts()
balance = pd.DataFrame({"Cantidad": cantidad, "Porcentaje": (cantidad / len(df) * 100).round(2)})
display(balance)
print("Razón clase mayoritaria / minoritaria:", round(cantidad.max() / cantidad.min(), 3))

ax = sns.countplot(data=df, x="clase", order=cantidad.index)
ax.bar_label(ax.containers[0])
plt.title("Distribución de la variable objetivo clase")
numerar(2)
plt.show()
```

```python
# Grafico la matriz de correlación de Pearson entre las variables predictoras
corr = df[num_cols].corr(method="pearson")
plt.figure(figsize=(13, 10))
ax = sns.heatmap(corr, vmin=-1, vmax=1, center=0,
                 cmap=sns.diverging_palette(20, 220, n=200),
                 square=True, annot=True, fmt=".2f", annot_kws={"size": 7})
ax.set_xticklabels(ax.get_xticklabels(), rotation=45, horizontalalignment="right")
plt.title("Correlación de Pearson entre variables predictoras")
numerar(3)
plt.show()
```

```python
# (a) Valores faltantes: muestro la fila que los contiene
display(df[df.isna().any(axis=1)])
```

```python
# (b) Registros duplicados: cuento cuántos hay por clase
print("Filas duplicadas:", df.duplicated().sum())
print(df[df.duplicated()]["clase"].value_counts().to_string())
```

**Output** (del notebook, resumido):

```text
lenteja 109 | manzana 55 | algodon 14 | garbanzo 12 | resto 8
```

```python
# (c) Atípicos: cuento los valores fuera de [Q1 - 1.5*IQR, Q3 + 1.5*IQR] en cada variable
filas = []
for col in num_cols:
    q1, q3 = df[col].quantile([0.25, 0.75])
    iqr = q3 - q1
    n = ((df[col] < q1 - 1.5 * iqr) | (df[col] > q3 + 1.5 * iqr)).sum()
    filas.append({"Variable": col, "Atípicos": n, "Porcentaje": round(n / len(df) * 100, 1),
                  "Mínimo": df[col].min(), "Máximo": df[col].max()})
display(pd.DataFrame(filas).set_index("Variable"))

# Busco los valores imposibles: pH mayor que 14, humedad relativa mayor que 100 % y arcilla mayor que 100 %
# >> Atípico estadístico no es lo mismo que valor imposible (pH > 14)
imposibles = (df["ph"] > 14) | (df["humedad"] > 100) | (df["arcilla"] > 100)
display(df[imposibles])
```

```python
# Elimino las filas imposibles, los duplicados y la fila con nulos
# >> Saca imposibles, duplicados y nulos; conserva los atípicos plausibles
df_clean = df[~imposibles].drop_duplicates().dropna()
print("Filas:", len(df), "->", len(df_clean), "| eliminadas:", len(df) - len(df_clean))

cantidad = df_clean["clase"].value_counts()
display(pd.DataFrame({"Cantidad": cantidad, "Porcentaje": (cantidad / len(df_clean) * 100).round(2)}))
print("Razón clase mayoritaria / minoritaria:", round(cantidad.max() / cantidad.min(), 3))
```

**Output** (del notebook, resumido):

```text
Filas: 50004 -> 49803 | eliminadas: 201
```

```python
# Codifico clase como enteros de 0 a 9 (orden alfabético)
# >> le.classes_ permite volver de número a nombre
le = LabelEncoder()
y = le.fit_transform(df_clean["clase"])
X = df_clean.drop(columns="clase")
print(dict(enumerate(le.classes_)))

# Estandarizo las predictoras con StandardScaler y verifico media 0 y desvío 1
# >> X_std es solo para inspeccionar y graficar; los modelos escalan dentro del pipeline
X_std = StandardScaler().set_output(transform="pandas").fit_transform(X)
display(X_std.describe().loc[["mean", "std"]].round(3))
```

```python
# Grafico los boxplots de las variables estandarizadas para ver los atípicos que conservamos
plt.figure(figsize=(14, 5))
sns.boxplot(data=X_std)
plt.xticks(rotation=45, ha="right")
plt.title("Boxplots de las variables predictoras estandarizadas")
numerar(4)
plt.show()
```

## 2. SVM lineal

`C` controla cuánto se castigan los errores de entrenamiento: bajo = margen amplio y modelo simple; alto = se ajusta más.

```python
# Defino la validación cruzada estratificada de 5 folds y las tres métricas
# >> Los mismos folds para los tres modelos: comparación justa
skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=SEED)
# >> weighted pondera cada clase por su cantidad de casos
scoring = {"precision": "precision_weighted", "recall": "recall_weighted", "accuracy": "accuracy"}


# Defino una función que elige la configuración más rápida entre las que quedan a un desvío de la mejor Accuracy media
# >> 1) busca la mejor Accuracy media
# >> 2) acepta todo lo que esté a un desvío de ella
# >> 3) de esos, devuelve el que entrena más rápido
def mas_rapida(cv_results):
    res = pd.DataFrame(cv_results)
    mejor = res["mean_test_accuracy"].idxmax()
    umbral = res.loc[mejor, "mean_test_accuracy"] - res.loc[mejor, "std_test_accuracy"]
    return res.loc[res["mean_test_accuracy"] >= umbral, "mean_fit_time"].idxmin()
```

**Ejemplo de `mas_rapida`:**

```text
config  accuracy  std    tiempo
A       0.886     0.003  89 s    <- mejor media; umbral = 0.883
B       0.885     0.002  33 s    <- entra y es la más rápida: ELEGIDA
C       0.869     0.004  25 s    <- más rápida, pero no entra
```

```python
# Busco C con GridSearchCV sobre todo el conjunto limpio; el StandardScaler va dentro del pipeline
# >> El prefijo svc__ apunta al parámetro del paso SVC dentro del pipeline
# >> refit=función: ella decide el ganador; n_jobs=-1 usa todos los núcleos
grid_lineal = GridSearchCV(make_pipeline(StandardScaler(), SVC(kernel="linear", random_state=SEED)),
                           {"svc__C": [0.01, 0.1, 1, 10, 100]},
                           cv=skf, scoring=scoring, refit=mas_rapida, n_jobs=-1)
grid_lineal.fit(X, y)

# Armo la tabla con la media y el desvío de cada métrica en los 5 folds
res = pd.DataFrame(grid_lineal.cv_results_)
res_lineal = pd.DataFrame({"C": res["param_svc__C"]})
for m in scoring:
    res_lineal[m + " media"] = res["mean_test_" + m]
    res_lineal[m + " std"] = res["std_test_" + m]
res_lineal["tiempo de fit (s)"] = res["mean_fit_time"]
display(res_lineal.round(3))
print("Configuración elegida:", grid_lineal.best_params_)
```

**Output** (del notebook, resumido):

```text
C       accuracy   tiempo de fit
0.01    0.605       45 s
0.1     0.618       50 s
1       0.622       95 s   <- elegido
10      0.623      161 s
100     0.623      549 s
```

```python
# Grafico las tres métricas medias con su desvío en función de C
for m in scoring:
    plt.errorbar(res_lineal["C"], res_lineal[f"{m} media"], yerr=res_lineal[f"{m} std"],
                 marker="o", capsize=3, label=m)
# >> C va en potencias de 10
plt.xscale("log")
plt.xlabel("C")
plt.ylabel("Media de los 5 folds")
plt.title("SVM lineal: métricas según C")
plt.legend()
numerar(5)
plt.show()
```

La frontera recta no alcanza: subir `C` casi no mejora y cuesta mucho más tiempo.

## 3. SVM RBF

El kernel gaussiano permite fronteras curvas. `gamma` define el alcance de cada punto: bajo = frontera suave; alto = muy detallada.

```python
# Busco C y gamma con GridSearchCV (16 combinaciones) sobre todo el conjunto limpio
# >> 4 x 4 = 16 combinaciones x 5 folds = 80 entrenamientos
param_rbf = {"svc__C": [0.1, 1, 10, 100], "svc__gamma": [0.001, 0.01, 0.1, 1]}
grid_rbf = GridSearchCV(make_pipeline(StandardScaler(), SVC(kernel="rbf", random_state=SEED)),
                        param_rbf, cv=skf, scoring=scoring, refit=mas_rapida, n_jobs=-1)
grid_rbf.fit(X, y)

# Armo la tabla con la media y el desvío de cada métrica en los 5 folds
res = pd.DataFrame(grid_rbf.cv_results_)
res_rbf = pd.DataFrame({"C": res["param_svc__C"], "gamma": res["param_svc__gamma"]})
for m in scoring:
    res_rbf[m + " media"] = res["mean_test_" + m]
    res_rbf[m + " std"] = res["std_test_" + m]
res_rbf["tiempo de fit (s)"] = res["mean_fit_time"]
display(res_rbf.sort_values("accuracy media", ascending=False).round(3))
print("Configuración elegida:", grid_rbf.best_params_)
```

**Output** (del notebook, resumido):

```text
C     gamma  accuracy  tiempo
10    1      0.886     89 s
100   0.1    0.885     33 s   <- elegido
1     1      0.881     87 s
0.1   0.001  0.518    103 s
```

```python
# Grafico la media y el desvío de la Accuracy según C y gamma
fig, axes = plt.subplots(1, 2, figsize=(13, 4.5))
for ax, (col, titulo) in zip(axes, [("accuracy media", "Accuracy: media de los 5 folds"),
                                    ("accuracy std", "Accuracy: desviación estándar")]):
    # >> pivot convierte la tabla larga en una matriz C x gamma
    sns.heatmap(res_rbf.pivot(index="C", columns="gamma", values=col), annot=True, fmt=".3f", cmap="viridis", ax=ax)
    ax.set_title(titulo)
plt.suptitle("SVM RBF: interacción entre C y gamma")
numerar(6)
plt.show()
```

## 4. Random Forest

Cada árbol ve una muestra distinta de filas y un subconjunto de variables en cada corte; la predicción es por votación. No necesita escalado.

```python
# Busco n_estimators y max_depth con GridSearchCV (16 combinaciones); Random Forest se entrena sin estandarizar
# >> n_estimators: cantidad de árboles; max_depth: profundidad máxima
param_rf = {"n_estimators": [50, 100, 200, 500], "max_depth": [5, 10, 20, None]}
grid_rf = GridSearchCV(RandomForestClassifier(random_state=SEED), param_rf,
                       cv=skf, scoring=scoring, refit=mas_rapida, n_jobs=-1)
grid_rf.fit(X, y)

# Armo la tabla con la media y el desvío de cada métrica en los 5 folds
res = pd.DataFrame(grid_rf.cv_results_)
res_rf = pd.DataFrame({"max_depth": res["param_max_depth"], "n_estimators": res["param_n_estimators"]})
for m in scoring:
    res_rf[m + " media"] = res["mean_test_" + m]
    res_rf[m + " std"] = res["std_test_" + m]
res_rf["tiempo de fit (s)"] = res["mean_fit_time"]
display(res_rf.sort_values("accuracy media", ascending=False).round(3))
print("Configuración elegida:", grid_rf.best_params_)
```

**Output** (del notebook, resumido):

```text
max_depth  árboles  accuracy  tiempo
None       500      0.917     69 s
None       50       0.914      8 s   <- elegido
10         500      0.843     56 s
5          500      0.646     32 s
```

```python
# Grafico la media y el desvío de la Accuracy según n_estimators y max_depth
res_rf["max_depth"] = res_rf["max_depth"].map(str)
fig, axes = plt.subplots(1, 2, figsize=(13, 4.5))
for ax, (col, titulo) in zip(axes, [("accuracy media", "Accuracy: media de los 5 folds"),
                                    ("accuracy std", "Accuracy: desviación estándar")]):
    sns.heatmap(res_rf.pivot(index="n_estimators", columns="max_depth", values=col)[["5", "10", "20", "None"]],
                annot=True, fmt=".3f", cmap="viridis", ax=ax)
    ax.set_title(titulo)
plt.suptitle("Random Forest: interacción entre n_estimators y max_depth")
numerar(7)
plt.show()
```

```python
# Armo una tabla con la importancia de cada variable en el Random Forest elegido y la grafico
# >> best_estimator_ es el modelo elegido, reentrenado con todos los datos
importancias = pd.DataFrame({"features": X.columns, "importances": grid_rf.best_estimator_.feature_importances_})
importancias = importancias.sort_values(by="importances", ascending=False)
display(importancias.round(3))

plt.figure(figsize=(9, 6))
g = sns.barplot(data=importancias, x="importances", y="features")
sns.despine(bottom=True, left=True)
g.set_title("Importancia de las características (Random Forest elegido)")
g.set(xlabel=None, ylabel=None, xticks=[])
for value in g.containers:
    g.bar_label(value, padding=2, fmt="%.3f")
numerar(8)
plt.show()
```

**Output** (del notebook, resumido):

```text
temp_min_mensual 0.110 | temperatura 0.090 | lluvia 0.090
radiacion_solar 0.089 | temp_max_mensual 0.088 | humedad 0.088
```

## 5. Comparación

```python
# Armo la tabla comparativa con la configuración elegida de cada algoritmo
grids = {"SVM lineal": grid_lineal, "SVM RBF": grid_rbf, "Random Forest": grid_rf}
filas = []
for nombre, g in grids.items():
    res = pd.DataFrame(g.cv_results_)
    # >> Posición de la configuración elegida en cv_results_
    i = g.best_index_
    fila = {"algoritmo": nombre, "configuración": g.best_params_}
    for m in scoring:
        fila[m + " media"] = res.loc[i, "mean_test_" + m]
        fila[m + " std"] = res.loc[i, "std_test_" + m]
    fila["tiempo de fit (s)"] = res.loc[i, "mean_fit_time"]
    filas.append(fila)
display(pd.DataFrame(filas).round(3))
```

**Output** (del notebook, resumido):

```text
algoritmo      config               accuracy  std    tiempo
SVM lineal     C=1                   0.622    0.005   95 s
SVM RBF        C=100, gamma=0.1      0.885    0.002   33 s
Random Forest  None, 50 árboles      0.914    0.004    8 s
```

```python
# Armo la configuración elegida de cada algoritmo, la entreno con 4 folds, predigo el primer fold y grafico sus matrices de confusión
# >> Toma los índices del primer fold
entrena, prueba = next(skf.split(X, y))
modelos = {
    "SVM lineal (C=1)": make_pipeline(StandardScaler(), SVC(kernel="linear", C=1, random_state=SEED)),
    "SVM RBF (C=100, gamma=0.1)": make_pipeline(StandardScaler(), SVC(kernel="rbf", C=100, gamma=0.1, random_state=SEED)),
    "Random Forest (max_depth=None, 50 árboles)": RandomForestClassifier(n_estimators=50, max_depth=None, random_state=SEED),
}
fig, axes = plt.subplots(1, 3, figsize=(27, 8))
for ax, (nombre, modelo) in zip(axes, modelos.items()):
    # >> Entrena con 4 folds y predice el restante
    pred = modelo.fit(X.iloc[entrena], y[entrena]).predict(X.iloc[prueba])
    cm = confusion_matrix(y[prueba], pred)
    ConfusionMatrixDisplay(cm, display_labels=le.classes_).plot(ax=ax, colorbar=False, xticks_rotation=45)
    ax.set_title(f"{nombre}: accuracy en el primer fold = {accuracy_score(y[prueba], pred):.4f}")
plt.suptitle("Matrices de confusión de la configuración elegida de cada algoritmo (primer fold de la validación cruzada)")
numerar(9)
plt.show()
```

**Output** (del notebook, resumido):

```text
Accuracy en el primer fold: lineal 0.619 | RBF 0.885 | RF 0.911
```

**Elegido:** Random Forest (mejor accuracy, más rápido y permite ver importancia de variables). En el primer fold, `maiz` fue la clase más difícil.

## Puntos para revisar antes de la defensa
- **`mas_rapida` depende del reloj:** los tiempos cambian según la máquina y la carga (más aún con `n_jobs=-1`). Con `SEED` fija las métricas se repiten, pero la configuración elegida podría cambiar.
- **No hay test separado:** la misma validación cruzada elige hiperparámetros y reporta el resultado, así que la cifra puede ser algo optimista. El enunciado pide validación cruzada sobre todo el conjunto limpio; para una estimación más estricta existe la validación cruzada anidada.
- **`C=100` en RBF está en el borde de la grilla:** valdría la pena probar valores mayores (el notebook ya lo anota como limitación).

---

# Resumen: qué idea deja cada TP

| TP | Tipo de problema | Idea central |
|---|---|---|
| 1 | No supervisado | Estandarizar, reducir y agrupar; los grupos no tienen por qué coincidir con las etiquetas |
| 2 | Regresión y clasificación | Separar train/test y ajustar el preprocesamiento solo con train |
| 3 | Clasificación multiclase | Comparar modelos con los mismos folds, mirando métrica, variabilidad y costo |
