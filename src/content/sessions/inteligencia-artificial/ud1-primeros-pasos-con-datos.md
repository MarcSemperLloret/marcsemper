---
title: "Fundamentos de NumPy y pandas"
label: "UD1 · Comprender y organizar datos"
section: "ud-01"
order: 1
lang: "es"
summary: "Representación de datos numéricos con NumPy y análisis de tablas con pandas: selección, transformación, valores ausentes y resúmenes de datos educativos."
showUnitIntro: false
modality: "Formación asíncrona"
outcomes:
  - "Distinguir Colab, Python y las bibliotecas NumPy y pandas."
  - "Leer instrucciones sencillas e interpretar sus resultados."
  - "Comprender posiciones, dimensiones y operaciones con arrays."
  - "Seguir la selección, el filtrado y el resumen de una tabla educativa."
  - "Interpretar medias teniendo en cuenta las ausencias y los recuentos."
requirements:
  - "Navegador web."
  - "Google Colab permite reproducir los ejemplos; una cuenta de Google permite guardar una copia del cuaderno."
priorKnowledge:
  - "Reconocer filas, columnas y una media aritmética. No se presupone experiencia con Python."
date: "2026-11-27"
---

NumPy y pandas proporcionan dos representaciones complementarias de los datos: el array numérico y la tabla con etiquetas. Esta unidad introduce sus operaciones fundamentales mediante registros educativos ficticios y examina cómo interpretar los resultados, especialmente cuando existen valores ausentes.

## Sesión 1 · Representación y análisis básico de datos con NumPy y pandas

### 1. Los datos y las herramientas de análisis

Una tabla educativa puede reunir identificadores de estudiantes, grupos, calificaciones y actividades entregadas. Para analizarla es necesario establecer qué representa cada fila, qué significa cada columna y qué operaciones son apropiadas para sus valores. Seleccionar registros o calcular una media son operaciones sencillas, pero su interpretación depende de esa estructura inicial.

Python permite expresar estas operaciones mediante instrucciones que pueden conservarse y ejecutarse de nuevo. NumPy y pandas amplían el lenguaje con estructuras y funciones especializadas. NumPy se centra en arrays, conjuntos de valores organizados en uno o varios ejes; pandas incorpora tablas con nombres de columnas y etiquetas de fila. Ambas bibliotecas se utilizan en análisis de datos y en la preparación de información para sistemas de inteligencia artificial.

| Herramienta | Función |
| --- | --- |
| Python | Lenguaje en el que se expresan las instrucciones. |
| Google Colab | Entorno para ejecutar Python en un cuaderno desde el navegador. |
| NumPy | Representación y cálculo con arrays numéricos. |
| pandas | Organización, selección y resumen de tablas etiquetadas. |

Una **biblioteca** es un conjunto de componentes de software que ofrece funciones reutilizables. Por ejemplo, el cálculo de una media o la lectura de una tabla pueden realizarse con funciones existentes, sin programar cada paso del procedimiento.

![Colab es el entorno; NumPy organiza números y pandas organiza tablas con nombres.](/teaching/inteligencia-artificial/images/recorrido-datos.svg)

Los ejemplos emplean registros ficticios de evaluación. Los identificadores A01, A02 y B01 no corresponden a estudiantes reales. Este contexto permite estudiar la organización de los datos y distinguir los resultados de un cálculo de las conclusiones educativas que podrían extraerse de ellos. Calcular una media o filtrar una tabla es análisis de datos; estas operaciones, por sí solas, no constituyen el entrenamiento de un modelo de inteligencia artificial.

### 2. El cuaderno de Google Colab

Google Colab permite ejecutar Python desde el navegador sin instalar un entorno de desarrollo local. El documento de trabajo es un **cuaderno**, un archivo que combina texto, código y resultados. Su extensión habitual es `.ipynb`.

El cuaderno se organiza en celdas. Las celdas de texto contienen explicaciones; las de código contienen instrucciones ejecutables. Al ejecutar una celda de código, la salida aparece debajo. No todas las instrucciones producen una salida visible: algunas definen variables, cargan bibliotecas o guardan archivos.

![Esquema de una explicación, una celda de código que calcula una media y el resultado 8.0.](/teaching/inteligencia-artificial/images/cuaderno-colab.svg)

La media de 6, 8 y 10 es 8. En Python puede aparecer como `8.0`, con un punto como separador decimal. Ambas escrituras representan el mismo valor numérico, aunque corresponden a tipos de dato distintos: un entero y un número de coma flotante.

#### Apertura y ejecución

Un cuaderno existente se abre desde la opción **Subir** del selector de cuadernos de Colab o mediante **Archivo → Subir cuaderno**. Los nombres pueden variar con el idioma de la interfaz. El botón de reproducción ejecuta la celda seleccionada; `Mayús + Intro` la ejecuta y pasa a la siguiente. Una copia guardada en Google Drive conserva las modificaciones del documento. Las operaciones de esta unidad pueden ejecutarse con CPU; no requieren una GPU.

El orden de ejecución forma parte del funcionamiento del cuaderno. Una celda que calcula una media depende de que previamente se haya ejecutado la que define los datos. Colab mantiene las variables en un **entorno de ejecución**, una máquina remota que ejecuta Python.

Guardar el documento no equivale a conservar el estado de ese entorno. Tras reiniciarlo, las variables deben reconstruirse ejecutando las celdas anteriores. Los archivos almacenados únicamente en la máquina remota también pueden perderse al eliminarse el entorno; su conservación requiere descargarlos o guardarlos en un almacenamiento persistente, como Drive.

El error `NameError` indica que Python no reconoce un nombre. Puede deberse a una errata o a que no se ha ejecutado su definición. Un cuaderno reproducible debe poder ejecutarse desde un entorno reiniciado, siguiendo el orden de sus celdas.

### 3. Variables, listas y funciones en Python

```python
nota = 8
nombre_grupo = "A"
notas_lista = [6, 8, 10]
print(nota)
```

**Resultado:**

```text
8
```

La instrucción `nota = 8` asocia el nombre `nota` con el número 8. Ese nombre es una **variable** y permite utilizar el valor en expresiones posteriores. El signo `=` representa una asignación; no una comparación matemática.

En `nombre_grupo = "A"`, las comillas delimitan un texto. Sin ellas, Python interpretaría A como un nombre que debería haberse definido. La lista `[6, 8, 10]` reúne tres valores en un orden determinado; los corchetes la delimitan y las comas separan sus elementos.

`print(nota)` muestra el valor asociado a `nota`. `print` es una **función**, una operación que se invoca escribiendo su nombre seguido de paréntesis. Los valores proporcionados entre esos paréntesis se denominan **argumentos**. En este caso, el argumento es la variable `nota` y la salida visible es 8.

#### El primer elemento ocupa la posición cero

```python
print(notas_lista[0])
print(notas_lista[1])
print(notas_lista[2])
```

**Resultado:**

```text
6
8
10
```

Las posiciones se numeran desde cero: 0, 1 y 2. El número utilizado para acceder a un elemento es su **índice**. Los corchetes delimitan una lista al crearla y permiten seleccionar un elemento cuando se escriben después de su nombre.

| Escritura | Significado |
| --- | --- |
| `=` | Guardar el resultado de la derecha bajo el nombre de la izquierda. |
| `==` | Comparar si dos valores son iguales. |
| `+`, `*`, `/` | Sumar, multiplicar y dividir. |
| `>=` | Comparar si un valor es mayor o igual que otro. |
| `# comentario` | Una explicación que Python no ejecuta. |
| `True` y `False` | Verdadero y falso: los valores de una condición. |
| `None` | Ausencia de un valor. No significa cero. |

### 4. Arrays numéricos con NumPy

El **array** es la estructura principal de NumPy. Organiza elementos en uno o varios ejes y tiene un tipo de dato común para sus elementos. En los ejemplos se emplean arrays numéricos, adecuados para expresar operaciones sobre un conjunto de valores.

El acceso a las bibliotecas requiere importarlas:

```python
import numpy as np
import pandas as pd
```

Estas instrucciones cargan NumPy y pandas con los alias convencionales `np` y `pd`. La importación no produce una salida visible. Los alias permiten identificar la biblioteca a la que pertenece cada función, por ejemplo `np.array` o `pd.DataFrame`.

Las calificaciones 6, 8 y 10 pueden representarse con un array de una dimensión:

```python
notas = np.array([6, 8, 10])
print(notas)
```

**Resultado:**

```text
[ 6  8 10]
```

La función `np.array` recibe la lista `[6, 8, 10]` y devuelve un array. La asignación lo asocia al nombre `notas`. La salida muestra los tres valores sin comas; esta diferencia de formato no modifica los datos. El espaciado depende de la alineación de los números.

El punto permite acceder a un componente de una biblioteca o de un objeto. En `np.array`, identifica una función de NumPy. En `notas.mean()`, da acceso a un **método**, una operación asociada al array `notas`:

```python
print(notas.mean())
```

**Resultado:**

```text
8.0
```

El método `mean()` calcula la media aritmética. Los paréntesis indican su ejecución. Para estos datos, el resultado procede de `(6 + 8 + 10) / 3 = 8` y se representa como número de coma flotante: `8.0`.

### 5. Forma e indexación de un array

```python
print(notas.shape)
print(notas.size)
```

**Resultado:**

```text
(3,)
3
```

El atributo `shape` devuelve la **forma** del array como una tupla: una secuencia ordenada e inmutable. Cada componente indica la longitud de un eje. En `(3,)` hay un único eje de longitud tres; la coma identifica una tupla con un solo elemento. El atributo `size` indica el número total de elementos, que en este caso también es tres.

Los atributos `shape` y `size` se consultan sin paréntesis porque describen propiedades del array. En cambio, `mean()` se invoca con paréntesis porque realiza una operación. Esta distinción entre atributos y métodos aparece también en pandas.

```python
print(notas[0])
print(notas[-1])
print(notas[0:2])
```

**Resultado:**

```text
6
10
[6 8]
```

`[0]` elige el primer valor; `[-1]`, el último. Un índice negativo cuenta desde el final. El tramo `[0:2]` incluye la posición 0 y excluye la 2: selecciona 0 y 1, con valores 6 y 8. Un tramo se denomina **slice**.

Un slice de NumPy puede compartir datos con el original. Si necesitamos modificar una selección independientemente, usamos `.copy()` para obtener una copia. Aquí solo consultamos valores.

### 6. Operaciones vectorizadas y selección condicional

Para expresar las notas sobre 100 en lugar de sobre 10, multiplicamos por diez:

```python
notas_sobre_100 = notas * 10
print(notas_sobre_100)
print(notas)
```

**Resultado:**

```text
[ 60  80 100]
[ 6  8 10]
```

La expresión realiza `6 * 10`, `8 * 10` y `10 * 10`. El array resultante se asocia a `notas_sobre_100`, mientras que `notas` conserva sus valores originales.

La expresión de operaciones sobre arrays completos se denomina **vectorización**. En este caso, NumPy multiplica cada elemento por el escalar 10 y devuelve un nuevo array, sin que sea necesario escribir un bucle en Python.

El significado de la multiplicación depende del tipo de objeto. En un array numérico se aplica a cada elemento. En una lista de Python, multiplicar por dos repite la secuencia completa. La conversión a NumPy es, por tanto, relevante para determinar el comportamiento de la expresión.

```python
print(notas.min())
print(notas.max())
print(notas.mean())
```

**Resultado:**

```text
6
10
8.0
```

`min()` da el menor valor; `max()`, el mayor; `mean()`, la media. Son descripciones distintas del conjunto. Ninguna explica por sí sola por qué se han obtenido esos resultados académicos.

#### Seleccionar mediante una condición

```python
seleccion = notas >= 8
print(seleccion)
print(notas[seleccion])
```

**Resultado:**

```text
[False  True  True]
[ 8 10]
```

Cada nota se compara con 8: 6 no cumple; 8 y 10 sí. Esa secuencia de verdaderos y falsos es una **máscara booleana**.

La expresión `notas[seleccion]` conserva los elementos cuyas posiciones corresponden a `True` y excluye los asociados a `False`. El resultado contiene 8 y 10, sin modificar el array original.

### 7. Arrays de dos dimensiones y ejes

Una segunda variable permite representar los registros en dos dimensiones. Cada fila contiene la calificación de un estudiante ficticio y su número de actividades entregadas:

```python
matriz = np.array([
    [6, 3],
    [8, 4],
    [10, 5],
])
print(matriz.shape)
```

**Resultado:**

```text
(3, 2)
```

Cada lista interior corresponde a una fila. El par `[6, 3]` representa una calificación de seis puntos y tres actividades entregadas. Este significado procede de la definición de las variables: el array no almacena los nombres de las columnas.

`(3, 2)` significa **tres filas y dos columnas**, en ese orden. Hay dos dimensiones o **ejes**, uno para las filas y otro para las columnas.

![Tres estudiantes con columnas de nota y actividades. La media por columna produce 8 y 4.](/teaching/inteligencia-artificial/images/array-ejes.svg)

```python
print(matriz[1, 0])
print(matriz[:, 0])
```

**Resultado:**

```text
8
[ 6  8 10]
```

`[1, 0]` se lee «fila de posición 1, columna de posición 0»: la nota del segundo registro. En `[:, 0]`, los dos puntos significan «todas las filas» y el cero elige la primera columna. Así recuperamos todas las notas.

#### Una media por columna: axis=0

```python
print(matriz.mean(axis=0))
```

**Resultado:**

```text
[8. 4.]
```

`axis=0` es un **argumento con nombre**: indica a `mean` sobre qué eje trabajar. El signo `=` dentro de esta llamada configura la operación; no crea una variable ni modifica el array.

Para la primera media se reúnen 6, 8 y 10: ocho puntos. Para la segunda, 3, 4 y 5: cuatro actividades. Se reduce el eje de las filas y queda un resultado por columna.

`axis=1` reuniría los valores de cada fila. NumPy podría calcularlo, pero mezclaría notas con cantidades de actividades: esa media no tendría un significado educativo claro. El programa sabe operar con números, no decidir si su interpretación tiene sentido.

### 8. Tablas etiquetadas con pandas

Las tablas educativas pueden combinar valores numéricos con identificadores y categorías, como el grupo de pertenencia. Su análisis requiere reconocer las columnas por su nombre y mantener la relación entre los campos de cada registro.

Un **DataFrame** es una estructura bidimensional de pandas con etiquetas de fila y nombres de columna. Cada columna puede tener su propio tipo de dato. Una **Series** es una estructura de una dimensión con un índice; seleccionar una columna de un DataFrame devuelve normalmente una Series.

La siguiente tabla constituye el conjunto de datos utilizado en los apartados posteriores:

| Índice | estudiante | grupo | nota | actividades |
| --- | --- | --- | --- | --- |
| 0 | A01 | A | 6.0 | 3 |
| 1 | A02 | A | 8.0 | 4 |
| 2 | A03 | A | Sin dato | 2 |
| 3 | B01 | B | 5.0 | 2 |
| 4 | B02 | B | 7.0 | 3 |
| 5 | B03 | B | 9.0 | 4 |

Cada fila representa **un estudiante ficticio en esta actividad de evaluación**. `nota` es la calificación sobre 10; `actividades` cuenta entregas de la secuencia didáctica. El índice de la izquierda es una etiqueta generada por pandas, no otra medida educativa.

```python
datos = pd.DataFrame({
    "estudiante": ["A01", "A02", "A03", "B01", "B02", "B03"],
    "grupo": ["A", "A", "A", "B", "B", "B"],
    "nota": [6, 8, None, 5, 7, 9],
    "actividades": [3, 4, 2, 2, 3, 4],
})
display(datos)
```

**Estructura de la instrucción:**

1. `pd.DataFrame(...)` pide a pandas construir la tabla.
2. Las llaves delimitan un **diccionario** de Python: una asociación entre nombres y valores.
3. Cada nombre entre comillas será una columna. Los dos puntos lo separan de su lista de valores.
4. Las listas contienen seis elementos: los primeros forman la primera fila; los segundos, la segunda, etc. Aquí deben tener la misma longitud.
5. `None` ocupa la posición de la nota desconocida.
6. `datos =` guarda la tabla y `display(datos)` la muestra con formato en Colab.

**La salida es la tabla anterior**, con una diferencia: la ausencia aparece como `NaN`. Es un marcador de ausencia de esta columna numérica. En otros tipos puede aparecer `pd.NA`; lo importante es que no hay una nota observada.

En este ejemplo, pandas representa la columna con un tipo numérico de coma flotante que admite el marcador `NaN`. Por ello las calificaciones se muestran como 6.0, 8.0, etc. Esta representación no altera su valor ni aumenta la precisión de la evaluación.

### 9. Inspección y selección de datos

```python
print(datos.shape)
display(datos.head(2))
```

**Resultado de `shape`:**

```text
(6, 4)
```

**Resultado de `head(2)`:**

| Índice | estudiante | grupo | nota | actividades |
| --- | --- | --- | --- | --- |
| 0 | A01 | A | 6.0 | 3 |
| 1 | A02 | A | 8.0 | 4 |

Hay seis filas y cuatro columnas de datos: el índice no cuenta como una quinta columna. `head` muestra las primeras filas y su argumento decide cuántas.

#### Una columna o varias

```python
columna_notas = datos["nota"]
display(columna_notas)
```

**Resultado, representado como una columna con su índice:**

| Índice | nota |
| --- | --- |
| 0 | 6.0 |
| 1 | 8.0 |
| 2 | NaN |
| 3 | 5.0 |
| 4 | 7.0 |
| 5 | 9.0 |

`datos["nota"]` devuelve una Series. Colab puede mostrarla como lista vertical con índices y tipo de datos, en vez de la tabla que usamos aquí para facilitar su lectura.

Para seleccionar varias columnas, proporcionamos una lista de nombres:

```python
tabla_notas = datos[["estudiante", "nota"]]
display(tabla_notas)
```

**Resultado:**

| Índice | estudiante | nota |
| --- | --- | --- |
| 0 | A01 | 6.0 |
| 1 | A02 | 8.0 |
| 2 | A03 | NaN |
| 3 | B01 | 5.0 |
| 4 | B02 | 7.0 |
| 5 | B03 | 9.0 |

Los corchetes exteriores seleccionan dentro de `datos`; los interiores crean la lista de nombres. Por eso son dobles. El resultado es un DataFrame de dos columnas; el original conserva las cuatro.

#### Una celda: etiquetas y posiciones

```python
print(datos.loc[1, "nota"])
print(datos.iloc[1, 2])
```

**Resultado:**

```text
8.0
8.0
```

`loc` selecciona por **etiquetas**: fila etiquetada como 1 y columna llamada `nota`. `iloc` selecciona por **posiciones**: segunda fila y tercera columna, contando desde cero. Aquí coinciden porque el índice inicial sigue el orden de las posiciones.

Después de un filtrado, las etiquetas pueden conservarse mientras cambian las posiciones. Por ello, la primera fila de una selección no tiene necesariamente la etiqueta 0. El siguiente apartado muestra este comportamiento.

### 10. Filtrado mediante condiciones

El filtrado permite obtener los registros que satisfacen una condición. Para seleccionar calificaciones mayores o iguales que 8, primero se evalúa la comparación sobre la columna `nota`:

```python
cumple = datos["nota"] >= 8
display(cumple)
```

**Resultado:**

| Índice | ¿Cumple la condición? |
| --- | --- |
| 0 | False |
| 1 | True |
| 2 | False |
| 3 | False |
| 4 | False |
| 5 | True |

Las calificaciones 8 y 9 satisfacen la comparación `>= 8`. En esta columna, la comparación de `NaN` con 8 devuelve `False`. Este resultado excluye el registro del filtro, pero no permite afirmar que su nota desconocida sea inferior a ocho.

```python
seleccionadas = datos.loc[cumple, ["estudiante", "nota"]]
display(seleccionadas)
```

**Resultado:**

| Índice | estudiante | nota |
| --- | --- | --- |
| 1 | A02 | 8.0 |
| 5 | B03 | 9.0 |

Dentro de `loc`, antes de la coma se eligen **filas** y después **columnas**. La máscara conserva las filas 1 y 5; la lista de nombres conserva estudiante y nota.

![Comparación de cada nota con 8: solo pasan A02 y B03. La nota de A03 sigue siendo desconocida.](/teaching/inteligencia-artificial/images/filtro-tabla.svg)

La primera fila del resultado ocupa la posición 0, pero conserva la etiqueta 1. `seleccionadas.iloc[0, 0]` y `seleccionadas.loc[1, "estudiante"]` devolverían ambas `A02`. No podemos intercambiar posiciones y etiquetas sin observar el índice.

El resultado es una consulta de los registros observados, sin modificación de las calificaciones ni de la tabla original.

### 11. Creación de columnas derivadas

```python
datos["nota_sobre_100"] = datos["nota"] * 10
display(datos[["estudiante", "nota", "nota_sobre_100"]])
```

**Resultado:**

| Índice | estudiante | nota | nota_sobre_100 |
| --- | --- | --- | --- |
| 0 | A01 | 6.0 | 60.0 |
| 1 | A02 | 8.0 | 80.0 |
| 2 | A03 | NaN | NaN |
| 3 | B01 | 5.0 | 50.0 |
| 4 | B02 | 7.0 | 70.0 |
| 5 | B03 | 9.0 | 90.0 |

La expresión situada a la derecha de `=` multiplica por diez los valores de `nota`. La asignación almacena el resultado en la nueva columna `nota_sobre_100`. El DataFrame pasa a tener cinco columnas y la columna `nota` conserva sus valores.

La operación propaga el valor ausente: donde no existe una nota observada tampoco existe un valor convertido. El cambio de escala conserva la proporción de la calificación; seis sobre diez equivale a sesenta sobre cien.

### 12. Valores ausentes y cálculo de medias

El registro A03 carece de una calificación observada. La ausencia puede corresponder a un dato pendiente de registro, una evaluación no realizada u otra circunstancia. La tabla, por sí sola, no permite determinar su causa.

```python
faltan = datos["nota"].isna()
print(faltan.sum())
display(datos.loc[faltan, ["estudiante", "grupo", "nota"]])
```

**Resultado del recuento:**

```text
1
```

**Registro seleccionado:**

| Índice | estudiante | grupo | nota |
| --- | --- | --- | --- |
| 2 | A03 | A | NaN |

`isna()` identifica ausencias mediante una máscara: solo la fila 2 tiene `True`. `sum()` cuenta los verdaderos como unos y los falsos como ceros; por eso muestra uno. No usamos `== np.nan`, que no es una prueba adecuada para detectar estas ausencias.

#### La media depende de cuántos datos conocemos

```python
print(datos["nota"].count())
print(datos["nota"].mean())
```

**Resultado:**

```text
5
7.0
```

`count()` cuenta las notas no ausentes: cinco. `mean()` omite la ausencia y calcula `(6 + 8 + 5 + 7 + 9) / 5 = 7`.

Si sustituyéramos la ausencia por cero, obtendríamos `35 / 6`, aproximadamente 5.83. Responderíamos a otra pregunta: cuál sería la media **si asignáramos un cero** a A03. No sería la media de las notas observadas.

En este análisis se conserva el registro y se mantiene la ausencia explícita. Cualquier tratamiento posterior requiere conocer el origen del dato y los criterios de evaluación aplicables. Sustituirlo por un valor concreto introduciría una decisión adicional que no está justificada por la información disponible.

### 13. Agrupación y resúmenes descriptivos

La agrupación permite calcular resúmenes separados para las categorías de una variable. En este conjunto de datos, el resultado esperado se obtiene directamente de las notas disponibles:

- **Grupo A:** tres registros, dos notas —6 y 8— y una ausencia. Media observada: `(6 + 8) / 2 = 7`.
- **Grupo B:** tres registros y tres notas —5, 7 y 9—. Media observada: `(5 + 7 + 9) / 3 = 7`.

![A tiene 6, 8 y una nota ausente; B tiene 5, 7 y 9. Ambos tienen media observada 7, con distinto número de notas disponibles.](/teaching/inteligencia-artificial/images/resumen-grupos.svg)

```python
notas_por_grupo = datos.groupby("grupo")["nota"]
resumen = notas_por_grupo.agg(["size", "count", "mean"])
display(resumen)
```

**Resultado:**

| grupo | size | count | mean |
| --- | --- | --- | --- |
| A | 3 | 2 | 7.0 |
| B | 3 | 3 | 7.0 |

**Interpretación de las instrucciones:**

1. `groupby("grupo")` reúne los registros que comparten el valor A o B. `["nota"]` elige la columna que nos interesa. Guardamos una agrupación preparada para calcular, no una media ya calculada.
2. `agg` significa «agregar» o «resumir». La lista solicita tres operaciones: `size` cuenta registros, `count` cuenta notas no ausentes y `mean` calcula la media de esas notas.

`grupo` pasa a ser el índice del resumen: A y B son sus etiquetas de fila. Las columnas reciben los nombres ingleses de las operaciones solicitadas.

Los grupos tienen la misma media observada, pero distinta información disponible y distinta distribución de notas. A aporta dos notas y B, tres. Una media igual no demuestra un aprendizaje equivalente. Tampoco podemos atribuir un resultado a una metodología docente: la tabla no contiene información para evaluar esa causa.

### 14. Lectura y escritura de archivos CSV

Además de construirse mediante instrucciones, un DataFrame puede obtenerse de un archivo. El formato **CSV** representa datos tabulares mediante texto: cada línea contiene un registro y un separador delimita sus campos.

Este es el contenido completo de un pequeño CSV:

```text
estudiante,grupo,nota
A01,A,6
A02,A,8
```

La primera línea contiene nombres de columnas; la segunda, los valores del primer registro. La coma separa campos; aquí no es un separador decimal.

La función `pd.read_csv` permite interpretar ese formato. El siguiente ejemplo utiliza el texto del propio cuaderno, de modo que la lectura no depende de un archivo externo:

```python
from io import StringIO

texto_csv = """estudiante,grupo,nota
A01,A,6
A02,A,8
"""

tabla_csv = pd.read_csv(StringIO(texto_csv))
display(tabla_csv)
```

**Resultado:**

| Índice | estudiante | grupo | nota |
| --- | --- | --- | --- |
| 0 | A01 | A | 6 |
| 1 | A02 | A | 8 |

`from io import StringIO` carga una herramienta para tratar texto como un archivo. Las triples comillas guardan varias líneas. `StringIO(texto_csv)` prepara el texto y `pd.read_csv(...)` lo convierte en DataFrame. Esta es otra tabla, distinta de `datos`.

Cuando los datos se encuentran en un archivo accesible desde el entorno de ejecución, `read_csv` recibe su ruta, por ejemplo `pd.read_csv("calificaciones.csv")`. Esta variante requiere que el archivo exista en esa ubicación.

Algunos CSV usan punto y coma entre campos y coma decimal. Para leer ese formato se añadirían `sep=";"` y `decimal=","` a la llamada a `read_csv`. La extensión `.csv` no garantiza un separador concreto: hay que observar el contenido.

#### Escritura del DataFrame

```python
datos.to_csv("resumen_docente.csv", index=False)
```

Esta celda **no muestra una tabla**: crea un archivo con las cinco columnas actuales de `datos`, incluida `nota_sobre_100`. La ausencia se guarda como campo vacío con esta configuración.

`index=False` evita añadir una columna con las etiquetas 0, 1, 2… No elimina `estudiante`, que sí es una columna de datos.

En Colab, el archivo aparece en el panel de archivos del entorno. Se puede descargar desde allí. No queda automáticamente en Drive por guardar el cuaderno.

### 15. Conversión de un DataFrame a un array

Un DataFrame puede convertirse en un array de NumPy. En el siguiente ejemplo se seleccionan las columnas `nota` y `actividades` de los registros con una calificación observada. La tabla completa se conserva por separado:

```python
con_nota = datos.dropna(subset=["nota"]).copy()
matriz_final = con_nota[["nota", "actividades"]].to_numpy()
print(matriz_final)
print(matriz_final.shape)
```

**Resultado:**

```text
[[6. 3.]
 [8. 4.]
 [5. 2.]
 [7. 3.]
 [9. 4.]]
(5, 2)
```

**Operaciones realizadas:**

1. `dropna` devuelve una tabla sin las filas con ausencias en las columnas indicadas por `subset`. Aquí solo miramos `nota`: A03 no aparece en el resultado.
2. `.copy()` crea una copia independiente, `con_nota`. El original `datos` sigue teniendo seis filas.
3. Los dobles corchetes seleccionan nota y actividades, en ese orden.
4. `to_numpy()` convierte esa selección en array. Hay cinco registros y dos variables: forma `(5, 2)`.

Hemos creado una tabla de trabajo para mostrar la conversión; **no es una regla general de eliminación de ausencias**. La ausencia sigue documentada en el original.

El array ya no conserva identificadores de estudiantes, nombres de columnas ni etiquetas de filas. Sabemos qué significa cada columna porque elegimos el orden. Para utilizarlo después, habría que conservar esa información aparte.

Una matriz numérica puede servir como entrada para ciertos modelos de aprendizaje automático. Esta conversión no determina qué modelo usar, qué predecir ni cómo evaluar su validez: son preguntas posteriores.

### 16. Alcance de las operaciones e interpretación

Las herramientas presentadas permiten representar datos, transformarlos y obtener resúmenes. No sustituyen la definición del problema ni los criterios necesarios para interpretar los resultados. Una hoja de cálculo puede ser suficiente para una tabla pequeña; NumPy y pandas resultan especialmente útiles cuando las operaciones deben integrarse en un programa y repetirse de forma consistente.

El array y el DataFrame cumplen funciones complementarias. NumPy facilita el cálculo numérico con estructuras de un tipo de dato común. pandas conserva etiquetas y admite columnas de tipos distintos. Convertir una tabla a un array puede ser apropiado para un cálculo posterior, pero exige conservar por separado el significado y el orden de sus variables.

También debe distinguirse la consulta de la modificación. Las selecciones presentadas producen resultados separados; la asignación de una columna nueva modifica el DataFrame. Identificar qué objeto contiene cada resultado permite seguir el proceso sin confundir los datos originales con sus transformaciones.

Por último, una ausencia no constituye una observación de valor cero. Su tratamiento requiere información sobre el origen y el significado del dato. El recuento de valores disponibles debe acompañar a los resúmenes cuando su omisión pueda alterar la interpretación.

### 17. Síntesis de las operaciones

| Necesidad | Escritura | Significado |
| --- | --- | --- |
| Crear un array | `np.array([6, 8, 10])` | Organizar tres números. |
| Consultar su forma | `notas.shape` | Conocer las posiciones de cada eje. |
| Calcular una media | `notas.mean()` | Resumir valores. |
| Operar sobre todos los elementos | `notas * 10` | Obtener otra escala. |
| Crear una tabla | `pd.DataFrame({...})` | Organizar columnas con nombre. |
| Elegir una columna | `datos["nota"]` | Obtener notas con sus etiquetas de fila. |
| Seleccionar filas y columnas | `datos.loc[cumple, ["estudiante", "nota"]]` | Consultar registros y campos seleccionados. |
| Detectar ausencias | `datos["nota"].isna()` | Identificar dónde falta una nota observada. |
| Resumir grupos | `groupby(...)` y `agg(...)` | Obtener resúmenes separados de A y B. |
| Leer y guardar tablas | `read_csv(...)` y `to_csv(...)` | Pasar de texto tabular a DataFrame y viceversa. |
| Obtener un array | `to_numpy()` | Convertir datos sin conservar sus etiquetas. |

El análisis requiere mantener la relación entre las operaciones y el significado de los datos. Una selección, una transformación de escala y una media responden a preguntas diferentes. La interpretación de sus resultados depende de las variables utilizadas, de las observaciones disponibles y de las limitaciones del conjunto analizado.
