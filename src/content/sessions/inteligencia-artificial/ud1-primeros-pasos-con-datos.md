---
title: "Primeros pasos con datos: NumPy y pandas"
label: "UD1 · Primeros pasos con datos"
section: "ud-01"
order: 1
lang: "es"
summary: "Una introducción visual a los arrays de NumPy y las tablas de pandas, con ejemplos resueltos en Google Colab y datos ficticios de sensores."
modality: "Explicaciones y demostraciones comentadas, sin ejercicios ni entrega"
outcomes:
  - "Entender cómo se ejecutan las celdas de un cuaderno en Google Colab."
  - "Interpretar la forma, los índices y las operaciones básicas de un array."
  - "Leer, seleccionar, filtrar y resumir los datos de un DataFrame."
  - "Reconocer valores ausentes y distinguir un resumen descriptivo de una conclusión."
requirements:
  - "Navegador, conexión a Internet y una cuenta de Google para guardar el cuaderno en Colab."
priorKnowledge:
  - "Nociones elementales de Python: variables, listas y llamadas a funciones. Se recuerdan al comienzo."
date: "2026-11-27"
---

Esta unidad empieza por las herramientas que permiten representar e inspeccionar datos antes de utilizarlos en inteligencia artificial. De momento contiene una sesión introductoria, con explicaciones y ejemplos completamente resueltos.

## Sesión 1 · NumPy y pandas básicos en Google Colab

### 1. Antes de un modelo, hay datos

Una aplicación de inteligencia artificial puede trabajar con imágenes, textos, sonidos o medidas de sensores. Antes de entrenar un modelo necesitamos entender qué contiene cada observación, cómo están organizados los datos y qué información falta.

En esta sesión usaremos **medidas ficticias de temperatura y humedad**. Son números elegidos para explicar las operaciones; no proceden de una campaña real ni permiten sacar conclusiones sobre el clima.

![Recorrido desde un cuaderno de Colab hasta arrays de NumPy y tablas de pandas.](/teaching/inteligencia-artificial/images/recorrido-datos.svg)

Las tres herramientas cumplen funciones diferentes:

| Herramienta | Qué aporta | Ejemplo |
| --- | --- | --- |
| Google Colab | Un cuaderno en el navegador donde combinar texto, código y resultados. | Ejecutar una celda y ver una tabla debajo. |
| NumPy | Arrays y operaciones numéricas sobre conjuntos de valores. | Sumar dos grados a todas las temperaturas. |
| pandas | Tablas con nombres de columnas e índices de filas. | Seleccionar temperaturas de un sensor y calcular su media. |

No vamos a entrenar todavía ningún modelo. Primero aprenderemos a leer los datos sobre los que podría trabajar.

### 2. Un cuaderno en Google Colab

El [cuaderno de esta sesión](/teaching/inteligencia-artificial/sesion-1-numpy-pandas.ipynb) contiene las explicaciones y el código en el mismo orden que estos apuntes.

1. Descarga el archivo `.ipynb` del enlace anterior.
2. Abre [Google Colab](https://colab.research.google.com/).
3. En el selector de cuadernos, usa **Subir** y selecciona el archivo. Si ya tienes un cuaderno abierto, puedes hacerlo desde **Archivo → Subir cuaderno**. Los nombres pueden variar con el idioma de la interfaz.
4. Guarda una copia en tu Google Drive si quieres conservar los cambios.

Un cuaderno tiene **celdas de texto** —las explicaciones— y **celdas de código**, que ejecutan Python. El resultado aparece debajo de la celda que lo produjo. El botón de reproducción ejecuta una celda; `Mayús + Intro` la ejecuta y avanza a la siguiente.

![Esquema de una celda de texto, una celda de código y su resultado en un cuaderno; no es una captura de la interfaz.](/teaching/inteligencia-artificial/images/cuaderno-colab.svg)

El código se ejecuta en un entorno remoto. Las variables viven en la memoria de ese entorno: si se reinicia, desaparecen. El cuaderno guardado conserva el texto y el código, pero **guardar el cuaderno no equivale a guardar la memoria de Python**. Los archivos creados dentro del entorno también pueden perderse al eliminarse la máquina virtual; hay que descargarlos o guardarlos en Drive si se quieren conservar.

Por eso los ejemplos se leen y ejecutan **de arriba abajo**. Si una celda utiliza `np` antes de haber ejecutado el import, aparecerá `NameError`. Para comprobar que un cuaderno es reproducible, se reinicia el entorno y se ejecutan todas las celdas en orden.

Para estos ejemplos basta una CPU. No hace falta activar una GPU ni contratar un plan de pago. Las versiones de las bibliotecas pueden cambiar en Colab; la primera celda permite saber cuáles se están utilizando:

```python
import numpy as np
import pandas as pd

print("NumPy:", np.__version__)
print("pandas:", pd.__version__)
```

`import` carga una biblioteca. `as np` y `as pd` les dan nombres cortos, convencionales, que utilizaremos en todo el cuaderno. La primera ejecución puede tardar mientras Colab conecta el entorno. Si un entorno personalizado no tiene estas bibliotecas, una celda con `%pip install numpy pandas` permite instalarlas; no es necesario hacerlo si los imports ya funcionan.

### 3. El mínimo de Python que vamos a leer

```python
temperatura = 20
lecturas = [18, 20, 22]
sensor = {"nombre": "Norte", "temperatura": temperatura}

print(lecturas[0])
print(sensor["nombre"])
```

Resultado:

```text
18
Norte
```

`=` asigna un valor a una variable. Una **lista** guarda una secuencia entre corchetes; un **diccionario** asocia claves con valores entre llaves. Las posiciones empiezan en **cero**: `lecturas[0]` es el primer elemento. En el diccionario, en cambio, `"nombre"` es una clave que identifica el dato.

`print(...)` muestra un resultado. Las líneas que empiezan por `#` son comentarios: explican el código y no se ejecutan. Más adelante aparecerá `None`, que en Python representa la ausencia de un valor.

### 4. NumPy: de una lista a un array

Un **array** organiza elementos con un mismo tipo de datos. Aquí lo usaremos para representar medidas numéricas. Al convertir una lista con `np.array`, obtenemos un objeto que sabe operar numéricamente sobre todos sus elementos.

```python
temperaturas = np.array([18, 20, 22])

print(temperaturas)
print(temperaturas.shape)
print(temperaturas.ndim)
print(temperaturas.size)
print(temperaturas.dtype.kind)
```

Resultado:

```text
[18 20 22]
(3,)
1
3
i
```

- `shape` describe la **forma**: `(3,)` significa un único eje con tres posiciones. La coma indica una tupla de un elemento en Python.
- `ndim` cuenta los ejes: aquí hay uno.
- `size` cuenta los elementos: tres.
- `dtype` identifica el tipo de los elementos. Su propiedad `kind` vale `i` para enteros con signo; el tamaño exacto de ese entero puede depender del entorno.

Una lista puede mezclar objetos de tipos diferentes. Un array de NumPy tiene un único `dtype`: al mezclar enteros y decimales, por ejemplo, puede convertir los enteros en decimales. No es simplemente una lista con otro nombre.

#### Seleccionar elementos y tramos

```python
print(temperaturas[0])
print(temperaturas[-1])
print(temperaturas[0:2])
```

Resultado:

```text
18
22
[18 20]
```

El índice `-1` accede al último elemento. En un tramo `inicio:fin`, el inicio se incluye y el final **se excluye**. Por eso `0:2` recoge las posiciones 0 y 1.

Un tramo de NumPy suele ser una **vista** de los datos originales: modificarlo puede modificar también el array del que procede. Cuando se necesita una copia independiente se utiliza `.copy()`. En esta sesión solo leeremos esos tramos.

### 5. Operar sobre varios números a la vez

```python
print(temperaturas + 2)
print(temperaturas * 2)
print(temperaturas.mean())
print(temperaturas.min())
print(temperaturas.max())
```

Resultado:

```text
[20 22 24]
[36 40 44]
20.0
18
22
```

`temperaturas + 2` suma dos a **cada elemento**. Esta forma de expresar una operación sobre un conjunto se llama **vectorización**. No necesitamos escribir un bucle en Python para recorrer las tres posiciones. Estas expresiones generan nuevos arrays; no modifican `temperaturas`.

Conviene distinguirlo de una lista de Python: `[18, 20, 22] * 2` repite la lista; no multiplica sus elementos. El tipo del objeto determina qué significa la operación.

`mean()`, `min()` y `max()` resumen el conjunto. La media es 20 porque `(18 + 20 + 22) / 3 = 20`. Una media describe el conjunto observado; no explica por qué se han producido esos valores.

#### Comparar produce una máscara

```python
mascara = temperaturas >= 20
print(mascara)
print(temperaturas[mascara])
```

Resultado:

```text
[False  True  True]
[20 22]
```

La comparación produce un array de valores booleanos. La **máscara** tiene una posición por cada temperatura: `True` conserva el dato y `False` lo descarta. Filtrar significa seleccionar; aquí no estamos corrigiendo ni eliminando los datos originales.

### 6. Dos dimensiones: filas y columnas

Ahora cada observación tendrá dos medidas: temperatura en grados Celsius y humedad relativa en porcentaje.

```python
medidas = np.array([
    [18, 40],
    [20, 50],
    [22, 60],
])

print(medidas.shape)
print(medidas[1, 0])
print(medidas[:, 0])
```

Resultado:

```text
(3, 2)
20
[18 20 22]
```

![Array de tres filas y dos columnas, con los índices de temperatura y humedad y el significado de axis 0 y axis 1.](/teaching/inteligencia-artificial/images/array-ejes.svg)

`(3, 2)` significa **tres filas y dos columnas**, en ese orden. `medidas[1, 0]` selecciona la fila 1 y la columna 0: el valor 20. Los dos puntos de `medidas[:, 0]` significan «todas las filas»; el cero selecciona la primera columna.

#### Qué significa axis

```python
print(medidas.mean(axis=0))
```

Resultado:

```text
[20. 50.]
```

`axis=0` reduce el eje de las filas: reúne las tres observaciones y deja **un resultado por columna**. La temperatura media es 20 °C y la humedad relativa media es 50 %.

`axis=1` reduciría las columnas y dejaría un resultado por fila. Se puede calcular, pero en esta tabla mezclaría temperatura con humedad: una media entre 18 °C y 40 % no tiene una unidad interpretable. **Que una operación sea válida para NumPy no significa que tenga sentido para los datos.**

El array no conoce los nombres ni las unidades de sus columnas. Esa información la hemos aportado nosotros. Para trabajar con nombres, registros y columnas de tipos distintos, resulta útil pandas.

### 7. pandas: una tabla con significado

Un **DataFrame** es una tabla con filas y columnas etiquetadas. Cada columna puede tener su propio tipo: texto para el sensor y números para sus medidas. Una **Series** es una estructura de una dimensión con índice; al seleccionar una columna del DataFrame obtenemos normalmente una Series.

```python
datos = pd.DataFrame({
    "sensor": ["Norte", "Norte", "Norte", "Sur", "Sur", "Sur"],
    "temperatura_c": [18, 20, None, 22, 24, 26],
    "humedad_pct": [40, 45, 50, 55, 60, 65],
})

display(datos)
```

`display` está disponible en los cuadernos de Colab y muestra una tabla con formato. Estos son los datos que contiene:

| Índice | sensor | temperatura_c | humedad_pct |
| --- | --- | --- | --- |
| 0 | Norte | 18.0 | 40 |
| 1 | Norte | 20.0 | 45 |
| 2 | Norte | NaN | 50 |
| 3 | Sur | 22.0 | 55 |
| 4 | Sur | 24.0 | 60 |
| 5 | Sur | 26.0 | 65 |

Los nombres `temperatura_c` y `humedad_pct` hacen explícitas las unidades. El índice de la izquierda identifica las filas; no es una medida del sensor. En este ejemplo coincide con las posiciones, pero un índice también puede contener otras etiquetas.

El `None` de la tercera temperatura se representa aquí como `NaN`, un valor ausente en una columna numérica de coma flotante. Dependiendo del tipo de columna, pandas también puede mostrar otros marcadores, como `pd.NA`. **Ausente no significa cero.**

### 8. Mirar la tabla antes de transformarla

```python
display(datos.head(3))
print(datos.shape)
datos.info()
display(datos.describe())
```

`head(3)` muestra las tres primeras filas. `shape` devuelve `(6, 3)`: seis filas y tres columnas, sin contar el índice. `info()` muestra los tipos de las columnas y cuántos valores no ausentes tiene cada una. `describe()` resume por defecto las columnas numéricas.

En `temperatura_c` habrá **cinco valores válidos** y en `humedad_pct`, seis. La temperatura media de las observaciones disponibles es 22 °C: `(18 + 20 + 22 + 24 + 26) / 5`. Esa media no permite conocer la lectura que falta ni garantiza que las observaciones disponibles sean representativas.

### 9. Seleccionar: nombres, etiquetas y posiciones

```python
columna = datos["temperatura_c"]
tabla = datos[["sensor", "temperatura_c"]]

print(type(columna).__name__)
print(type(tabla).__name__)
print(datos.loc[0, "sensor"])
print(datos.iloc[0, 1])
```

Resultado:

```text
Series
DataFrame
Norte
18.0
```

Un nombre entre corchetes selecciona una columna como Series. Una **lista de nombres** entre los corchetes selecciona un DataFrame: de ahí los dobles corchetes.

`loc` selecciona por **etiquetas**: aquí la fila etiquetada como 0 y la columna llamada `sensor`. `iloc` selecciona por **posiciones enteras**: primera fila y segunda columna. Coinciden en algunas selecciones de esta tabla porque usamos un índice sencillo; después de filtrar o cambiar el índice pueden dejar de coincidir.

#### Filtrar filas

```python
calidas = datos.loc[
    datos["temperatura_c"] >= 24,
    ["sensor", "temperatura_c"],
]
display(calidas)
```

Resultado:

| Índice | sensor | temperatura_c |
| --- | --- | --- |
| 4 | Sur | 24.0 |
| 5 | Sur | 26.0 |

Dentro de `loc`, primero aparece la condición sobre las filas y después las columnas que queremos mostrar. La selección conserva las etiquetas originales 4 y 5: no son las posiciones 0 y 1 de la tabla filtrada.

Para combinar condiciones se usan `&` —ambas— y `|` —al menos una—, con cada comparación entre paréntesis:

```python
display(datos.loc[
    (datos["sensor"] == "Sur") & (datos["humedad_pct"] >= 60)
])
```

Se seleccionan las mismas dos observaciones, esta vez con todas las columnas. `==` compara valores; `=` los asigna. Para estas condiciones sobre Series no se utilizan `and` y `or` de Python.

### 10. Crear una columna y ordenar

```python
datos["temperatura_f"] = datos["temperatura_c"] * 9 / 5 + 32

display(datos[["temperatura_c", "temperatura_f"]])
display(datos.sort_values("temperatura_c", ascending=False))
```

La nueva columna convierte Celsius a Fahrenheit. Las temperaturas válidas pasan a ser 64.4, 68.0, 71.6, 75.2 y 78.8 °F. La temperatura ausente sigue ausente: aplicar una fórmula no recupera una medida que no tenemos.

La asignación **añade una columna a `datos`**. En cambio, `sort_values` devuelve otra tabla ordenada; esta llamada no cambia el orden de `datos`. En la salida ordenada, 26 °C aparece primero y el ausente queda al final por defecto. Es frecuente necesitar nombres distintos para conservar el original y una transformación.

### 11. Los valores ausentes se identifican antes de decidir

```python
print(datos["temperatura_c"].isna().sum())
display(datos.loc[datos["temperatura_c"].isna()])
```

La primera línea muestra `1`. `isna()` genera una máscara y `sum()` cuenta sus valores verdaderos. La segunda muestra la observación del índice 2: falta la temperatura, pero sí conocemos el sensor y la humedad.

Se usa `isna()` para detectar ausencias; una comparación como `== np.nan` no es una prueba adecuada. Un valor ausente tampoco demuestra que el sensor se haya averiado: puede faltar por un error de transmisión, una importación o cualquier otra causa que estos datos no permiten distinguir.

Cuando una operación necesita temperaturas observadas, podemos construir una tabla específica:

```python
con_temperatura = datos.dropna(subset=["temperatura_c"]).copy()
print(len(datos))
print(len(con_temperatura))
```

Resultado:

```text
6
5
```

`subset` limita la comprobación a esa columna y `.copy()` crea una tabla independiente. Conservamos el original para no perder la información de que hubo una lectura incompleta.

Eliminar filas o rellenar ausencias con una media son decisiones de análisis, no arreglos universales. Si faltan precisamente las lecturas más extremas, por ejemplo, la media de las disponibles puede estar sesgada. Aquí dejamos visible la ausencia y no inventamos un valor.

### 12. Resumir por sensor

```python
resumen = datos.groupby("sensor").agg(
    registros=("temperatura_c", "size"),
    temperaturas_validas=("temperatura_c", "count"),
    temperatura_media_c=("temperatura_c", "mean"),
)
display(resumen)
```

Resultado:

| sensor | registros | temperaturas_validas | temperatura_media_c |
| --- | --- | --- | --- |
| Norte | 3 | 2 | 19.0 |
| Sur | 3 | 3 | 24.0 |

`groupby` reúne las filas que comparten el mismo sensor. `agg` indica qué cálculos aplicar a cada grupo y cómo llamar a sus resultados.

- `size` cuenta todos los registros, aunque falte la temperatura.
- `count` cuenta las temperaturas no ausentes.
- `mean` calcula la media omitiendo los valores ausentes.

Norte tiene tres registros, pero su media usa solo dos temperaturas. Mostrar el número de valores válidos junto a la media ayuda a interpretar qué información la sostiene. La diferencia entre 19 y 24 describe este pequeño conjunto ficticio; no demuestra un efecto del lugar ni permite generalizar a otras fechas.

#### Ver el resumen como gráfico

```python
import matplotlib.pyplot as plt

ax = resumen["temperatura_media_c"].plot.bar(
    color=["#2457a7", "#b45a36"], rot=0, figsize=(6, 3)
)
ax.set_title("Temperaturas medias observadas · datos ficticios")
ax.set_xlabel("Sensor")
ax.set_ylabel("Temperatura (°C)")
ax.set_ylim(0, 30)
plt.tight_layout()
plt.show()
```

En Colab aparece un gráfico con dos barras, de alturas 19 y 24. Se etiqueta la unidad y el eje vertical empieza en cero para facilitar la comparación de las alturas. El gráfico representa medias, no la dispersión ni la incertidumbre de esas medias; la tabla anterior sigue siendo necesaria para ver cuántas medidas las componen.

### 13. Leer y guardar un CSV

Un archivo **CSV** representa una tabla como texto: una línea por registro y un separador entre columnas. Este ejemplo usa un texto dentro del propio cuaderno para que funcione sin descargar ningún conjunto de datos:

```python
from io import StringIO

texto_csv = """sensor,temperatura_c,humedad_pct
Norte,18,40
Sur,24,60
"""

desde_csv = pd.read_csv(StringIO(texto_csv))
display(desde_csv)
```

`StringIO` permite que pandas lea ese texto como si fuera un archivo. `read_csv` interpreta la primera línea como nombres de columnas y las comas como separadores. El resultado tiene dos filas y tres columnas.

Con un archivo real subido al panel de archivos de Colab se escribiría `pd.read_csv("nombre_del_archivo.csv")`. Si utiliza punto y coma y coma decimal, habría que indicarlo con `sep=";"` y `decimal=","`. El formato real del archivo determina esos parámetros.

```python
datos.to_csv("lecturas_sensores.csv", index=False)
```

Esta última celda guarda la tabla completa —incluida la columna Fahrenheit— en el entorno de ejecución. `index=False` evita guardar el índice como una columna adicional. El archivo aparece en el panel de archivos de Colab y se puede descargar desde allí. Guardarlo en esa carpeta no lo copia automáticamente a Google Drive.

### 14. De la tabla a una matriz numérica

Para terminar, conectamos pandas con NumPy. Seleccionamos las dos variables numéricas originales y las filas que tienen temperatura observada:

```python
X = con_temperatura[["temperatura_c", "humedad_pct"]].to_numpy()

print(X)
print(X.shape)
```

Resultado:

```text
[[18. 40.]
 [20. 45.]
 [22. 55.]
 [24. 60.]
 [26. 65.]]
(5, 2)
```

Cada fila es una observación y cada columna una variable. `to_numpy()` devuelve un array; los nombres de las columnas y el índice dejan de formar parte del resultado. El orden de las columnas importa y se debe conservar aparte si se necesita interpretar la matriz después.

En muchos flujos de aprendizaje automático, una matriz como esta se usa como entrada. **Tener una matriz no implica tener los datos preparados para cualquier modelo**: todavía pueden importar las escalas, el tratamiento de ausencias, la separación de entrenamiento y evaluación o la definición de lo que queremos predecir. Esas decisiones quedan para sesiones posteriores.

### 15. Las ideas que conectan toda la sesión

| Si necesitamos… | La herramienta o expresión que hemos visto |
| --- | --- |
| Explicar y ejecutar código en el navegador | Un cuaderno de Google Colab |
| Operar con muchos números | Un array de NumPy |
| Entender sus dimensiones | `shape`, `ndim` y los ejes |
| Trabajar con filas y nombres de columnas | Un DataFrame de pandas |
| Seleccionar una parte de la tabla | Corchetes, `loc` e `iloc` |
| Seleccionar observaciones por una condición | Una máscara booleana |
| Detectar qué falta | `isna()` |
| Resumir por categorías | `groupby(...).agg(...)` |
| Intercambiar tablas como texto | `read_csv` y `to_csv` |
| Obtener una matriz numérica de una tabla | Selección de columnas y `to_numpy()` |

El recorrido ha sido **representar → inspeccionar → seleccionar → resumir**. Todos los ejemplos están resueltos; esta sesión no incluye ejercicios ni una entrega.

### Documentación de consulta

- [NumPy: guía oficial para principiantes](https://numpy.org/doc/stable/user/absolute_beginners.html).
- [pandas: tutoriales oficiales de introducción](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html).
- [pandas: datos ausentes](https://pandas.pydata.org/docs/user_guide/missing_data.html).
- [Google Colab: funcionamiento, almacenamiento y entornos de ejecución](https://research.google.com/colaboratory/faq.html).
