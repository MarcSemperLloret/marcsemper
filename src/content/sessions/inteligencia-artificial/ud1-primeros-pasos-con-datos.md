---
title: "NumPy y pandas desde cero para docentes"
label: "UD1 · Comprender y organizar datos"
section: "ud-01"
order: 1
lang: "es"
summary: "Autoaprendizaje para docentes sin experiencia previa en Python: conceptos, ejemplos educativos resueltos, diagramas y resultados explicados. Se puede comprender leyendo, sin ejecutar código."
modality: "Formación asíncrona · lectura guiada · sin ejercicios ni entrega"
outcomes:
  - "Distinguir Colab, Python y las bibliotecas NumPy y pandas."
  - "Leer instrucciones sencillas e interpretar sus resultados."
  - "Comprender posiciones, dimensiones y operaciones con arrays."
  - "Seguir la selección, el filtrado y el resumen de una tabla educativa."
  - "Interpretar medias teniendo en cuenta las ausencias y los recuentos."
requirements:
  - "Para leer: un navegador. No hace falta instalar programas ni abrir Colab."
  - "Para reproducir opcionalmente los ejemplos: Google Colab y una cuenta de Google para guardar una copia."
priorKnowledge:
  - "Reconocer filas, columnas y una media aritmética. No se presupone experiencia con Python."
date: "2026-11-27"
---

Esta unidad está dirigida al **profesorado que se inicia en el trabajo con datos**. Está diseñada para formación asíncrona: contiene las explicaciones, las imágenes, el código y los resultados necesarios para avanzar sin una exposición oral.

El cuaderno de Colab permite reproducir los ejemplos, pero no contiene información necesaria que falte en estos apuntes. No hay ejercicios ni entrega.

## Sesión 1 · Comprender NumPy y pandas: una guía para docentes

### 1. Cómo leer esta unidad

Imagina una tabla con identificadores de estudiantes, grupos, notas y actividades entregadas. En una hoja de cálculo podrías seleccionar una columna, filtrar registros y calcular una media. Vamos a comprender cómo se expresan esas operaciones con Python.

**No necesitas memorizar el código.** El objetivo es relacionar cada instrucción con una transformación concreta. Los conceptos se introducen antes de utilizarlos y los ejemplos incluyen el resultado y su interpretación.

Puedes seguir dos recorridos:

- **Solo lectura:** leer la explicación, observar el código y comparar su resultado con la interpretación. Todo lo necesario está en esta página.
- **Lectura con Colab:** seguir el mismo recorrido ejecutando las celdas del [cuaderno descargable](/teaching/inteligencia-artificial/sesion-1-numpy-pandas.ipynb). Se obtienen los resultados que mostramos aquí.

Todos los registros son **inventados**. Los identificadores A01, A02 o B01 no corresponden a estudiantes reales. Las notas sirven para explicar operaciones, no para automatizar decisiones de evaluación.

#### Lenguaje, entorno y bibliotecas

| Nombre | Qué es | Función |
| --- | --- | --- |
| **Python** | El lenguaje de las instrucciones. | Expresar qué guardar y qué operaciones realizar. |
| **Google Colab** | Un entorno para leer y ejecutar cuadernos en el navegador. | Presentar texto, código y resultados. |
| **NumPy** | Una biblioteca para trabajar con arrays: conjuntos organizados de valores. | Operar sobre secuencias o cuadrículas numéricas. |
| **pandas** | Una biblioteca para trabajar con tablas etiquetadas. | Seleccionar columnas por nombre, filtrar registros y resumir grupos. |

Una **biblioteca** es un conjunto de herramientas ya programadas. Gracias a ellas no escribimos desde cero la operación que calcula una media o lee un archivo.

![Colab es el entorno; NumPy organiza números y pandas organiza tablas con nombres.](/teaching/inteligencia-artificial/images/recorrido-datos.svg)

Estas herramientas se usan en inteligencia artificial para preparar y examinar datos. **Calcular una media o filtrar una tabla no es, por sí solo, entrenar un modelo de IA.** Esta unidad introduce las representaciones que encontraremos después.

### 2. Colab: texto, código y resultado

Un **cuaderno** intercala explicaciones y código ejecutable. Su extensión habitual es `.ipynb`. También puede guardar los resultados que produce el código.

Una **celda de texto** contiene una explicación; una **celda de código**, instrucciones de Python. Al ejecutar una celda de código, su resultado aparece debajo.

![Esquema de una explicación, una celda de código que calcula una media y el resultado 8.0. No es una captura de pantalla.](/teaching/inteligencia-artificial/images/cuaderno-colab.svg)

La media de 6, 8 y 10 es `8.0`. El punto es el separador decimal de Python: `8.0` representa el mismo valor numérico que 8, escrito como decimal.

#### Abrir el cuaderno es opcional

1. Descarga el [cuaderno de esta sesión](/teaching/inteligencia-artificial/sesion-1-numpy-pandas.ipynb).
2. Abre [Google Colab](https://colab.research.google.com/).
3. Elige **Subir** en el selector de cuadernos. Si ya hay uno abierto, busca **Archivo → Subir cuaderno**. Los nombres pueden variar con el idioma.
4. Guarda una copia en Drive si quieres conservar tus cambios.
5. Ejecuta las celdas de arriba abajo. El botón de reproducción ejecuta una celda; `Mayús + Intro` la ejecuta y pasa a la siguiente.

Basta una CPU: no hace falta activar una GPU. Puedes seguir leyendo sin abrir Colab.

#### Por qué importa el orden

Una celda que calcula la media necesita que antes se haya ejecutado la que crea las notas. Colab recuerda temporalmente los datos en un **entorno de ejecución**, la máquina remota que ejecuta Python.

Guardar el cuaderno conserva sus instrucciones, pero no garantiza conservar las variables en memoria. Al reiniciar el entorno hay que ejecutar las celdas de nuevo. Un archivo creado solo en esa máquina puede perderse al eliminarse el entorno: para conservarlo hay que descargarlo o guardarlo en Drive.

Si aparece `NameError`, Python no reconoce un nombre utilizado: puede faltar una celda anterior o haber una errata. Ejecutar el cuaderno en orden reconstruye sus datos; no es lo mismo que corregir una operación matemática equivocada.

### 3. El vocabulario mínimo de Python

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

**Lectura línea a línea:**

1. `nota = 8` guarda 8 bajo el nombre `nota`. Una **variable** permite referirnos a un valor sin repetirlo.
2. `nombre_grupo = "A"` guarda texto. Las comillas indican que A es contenido textual, no otra variable.
3. Los corchetes de `[6, 8, 10]` crean una **lista**, una secuencia ordenada. Las comas separan sus elementos.
4. `print(nota)` muestra el valor de `nota`.

`print` es una **función**: una herramienta a la que pedimos una operación mediante paréntesis. Los valores que le proporcionamos dentro se llaman **argumentos**. Una función puede devolver un resultado; aquí usamos `print` para mostrar información.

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

Las tres posiciones son 0, 1 y 2. Ese número es el **índice**. Aquí los corchetes consultan un elemento de la lista; antes delimitaban la lista completa.

| Escritura | Significado |
| --- | --- |
| `=` | Guardar el resultado de la derecha bajo el nombre de la izquierda. |
| `==` | Comparar si dos valores son iguales. |
| `+`, `*`, `/` | Sumar, multiplicar y dividir. |
| `>=` | Comparar si un valor es mayor o igual que otro. |
| `# comentario` | Una explicación que Python no ejecuta. |
| `True` y `False` | Verdadero y falso: los valores de una condición. |
| `None` | Ausencia de un valor. No significa cero. |

### 4. NumPy: una secuencia que sabe calcular

Una lista guarda valores. Un **array de NumPy** permite expresar operaciones numéricas sobre el conjunto. Primero cargamos las bibliotecas:

```python
import numpy as np
import pandas as pd
```

Estas líneas **no muestran una salida**, y es normal. `import` carga las herramientas. `as np` permite llamar a NumPy con el nombre corto `np`; `as pd` hace lo mismo con pandas. Son abreviaturas convencionales.

Ahora representamos tres notas:

```python
notas = np.array([6, 8, 10])
print(notas)
```

**Resultado:**

```text
[ 6  8 10]
```

`np.array(...)` utiliza la herramienta `array` de NumPy: recibe la lista y construye el array. `notas =` guarda el resultado. La ausencia de comas es la forma de mostrarlo, no un cambio en sus valores. El espaciado puede variar.

El punto de `np.array` indica que buscamos `array` dentro de `np`. También podemos pedir una operación al objeto `notas`:

```python
print(notas.mean())
```

**Resultado:**

```text
8.0
```

`mean` significa «media». Una operación asociada a un objeto se llama **método**; los paréntesis la ejecutan. El cálculo es `(6 + 8 + 10) / 3 = 8`.

### 5. Forma, posiciones y tramos

```python
print(notas.shape)
print(notas.size)
```

**Resultado:**

```text
(3,)
3
```

`shape` describe la **forma**: un eje con tres posiciones. La coma de `(3,)` forma parte de la escritura de una secuencia de dimensiones con un solo elemento; no indica que falte una segunda dimensión. `size` cuenta tres valores en total.

Son **atributos**, información que consultamos sin paréntesis. `mean()` era un método que ejecutábamos con paréntesis. Esa diferencia distingue consultar información de solicitar un cálculo.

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

### 6. Una operación para todos los valores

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

La operación realiza `6 * 10`, `8 * 10` y `10 * 10`. Guardamos el nuevo array con otro nombre. El original conserva sus valores.

Aplicar una operación al conjunto sin escribir un recorrido elemento a elemento en Python se llama **vectorización**. Aquí su consecuencia es sencilla: una instrucción se aplica a cada número.

Esto depende de usar un array. Una lista de Python multiplicada por dos repite su contenido; no multiplica cada número por dos. Por eso convertimos los datos antes de operar.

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

En `notas[seleccion]`, cada `True` deja pasar el número de su posición y cada `False` lo excluye. La selección contiene 8 y 10. No hemos borrado ni modificado el array original.

### 7. Dos dimensiones: una fila por estudiante

Añadimos el número de actividades entregadas. Tenemos tres registros, con dos valores por fila:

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

Cada lista interior describe una fila. `[6, 3]` significa «nota 6 y tres actividades». Nosotros decidimos el significado de las columnas; el array no guarda sus nombres.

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

### 8. pandas: una tabla con nombres

Una tabla docente también contiene identificadores y grupos. Necesitamos reconocer las columnas por su nombre y conservar el significado de las filas.

Un **DataFrame** es una tabla de pandas con filas y columnas etiquetadas. Podemos imaginar una tabla de una hoja de cálculo cuyas transformaciones se expresan con instrucciones. Una **Series** es una secuencia con etiquetas; al seleccionar una columna obtenemos normalmente una Series.

Este será el ejemplo para el resto de la unidad:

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

**Cómo se construye, paso a paso:**

1. `pd.DataFrame(...)` pide a pandas construir la tabla.
2. Las llaves delimitan un **diccionario** de Python: una asociación entre nombres y valores.
3. Cada nombre entre comillas será una columna. Los dos puntos lo separan de su lista de valores.
4. Las listas contienen seis elementos: los primeros forman la primera fila; los segundos, la segunda, etc. Aquí deben tener la misma longitud.
5. `None` ocupa la posición de la nota desconocida.
6. `datos =` guarda la tabla y `display(datos)` la muestra con formato en Colab.

**La salida es la tabla anterior**, con una diferencia: la ausencia aparece como `NaN`. Es un marcador de ausencia de esta columna numérica. En otros tipos puede aparecer `pd.NA`; lo importante es que no hay una nota observada.

Las notas aparecen como 6.0, 8.0, etc., porque pandas representa esta columna con decimales y un ausente. No hemos cambiado las calificaciones ni añadido precisión a su medida.

### 9. Orientarse y seleccionar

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

Después de filtrar, las etiquetas pueden conservarse aunque las posiciones cambien. La primera fila del resultado no tiene por qué llevar la etiqueta 0. Vamos a verlo.

### 10. Filtrar: dejar pasar las filas que cumplen

Queremos consultar notas mayores o iguales que 8. Primero observamos la condición:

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

8 cumple porque hemos escrito «mayor **o igual**». El 9 también cumple. En esta columna, comparar `NaN` con 8 da `False`: **no significa que la nota desconocida sea inferior a 8**. No hay una nota observada que pueda incluirse en esta selección.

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

La selección no modifica la tabla original ni decide qué calificación debe tener nadie.

### 11. Crear una columna: la misma nota en otra escala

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

La derecha calcula nuevos valores a partir de la columna `nota`. La izquierda los guarda en una columna nueva. Esta asignación sí modifica `datos`: ahora tiene cinco columnas. La columna original conserva sus valores.

La ausencia sigue ausente: multiplicar no recupera un dato desconocido. Tampoco añade otra evaluación: 60 sobre 100 representa la misma proporción que 6 sobre 10.

### 12. Una ausencia no es un cero

Sabemos que falta la nota de A03, pero no por qué. Puede estar pendiente de registro, faltar la evaluación o existir otra causa. **La tabla no permite elegir entre esas explicaciones.**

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

Aquí no rellenamos ni eliminamos ese registro. Decidir cómo tratarlo requiere conocer el significado del dato, el contexto y, en una evaluación real, los criterios aplicables. La herramienta calcula; interpretar sigue siendo una responsabilidad docente.

### 13. Agrupar y resumir sin esconder lo que falta

Antes del código, calculamos los dos grupos a la vista:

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

**Lectura de las instrucciones:**

1. `groupby("grupo")` reúne los registros que comparten el valor A o B. `["nota"]` elige la columna que nos interesa. Guardamos una agrupación preparada para calcular, no una media ya calculada.
2. `agg` significa «agregar» o «resumir». La lista solicita tres operaciones: `size` cuenta registros, `count` cuenta notas no ausentes y `mean` calcula la media de esas notas.

`grupo` pasa a ser el índice del resumen: A y B son sus etiquetas de fila. Las columnas reciben los nombres ingleses de las operaciones solicitadas.

Los grupos tienen la misma media observada, pero distinta información disponible y distinta distribución de notas. A aporta dos notas y B, tres. Una media igual no demuestra un aprendizaje equivalente. Tampoco podemos atribuir un resultado a una metodología docente: la tabla no contiene información para evaluar esa causa.

### 14. CSV: una tabla escrita como texto

Hasta ahora hemos escrito los datos dentro del código para seguir cada valor. Habitualmente pueden llegar como **CSV**, un archivo de texto con una línea por fila y un separador entre columnas.

Este es el contenido completo de un pequeño CSV:

```text
estudiante,grupo,nota
A01,A,6
A02,A,8
```

La primera línea contiene nombres de columnas; la segunda, los valores del primer registro. La coma separa campos; aquí no es un separador decimal.

Para que el ejemplo se pueda ejecutar sin subir archivos, leemos ese texto desde el propio cuaderno:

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

Con un archivo subido al panel de archivos de Colab, proporcionaríamos su ruta, por ejemplo `pd.read_csv("calificaciones.csv")`. No ejecutamos esa variante porque no hemos subido ese archivo.

Algunos CSV usan punto y coma entre campos y coma decimal. Para leer ese formato se añadirían `sep=";"` y `decimal=","` a la llamada a `read_csv`. La extensión `.csv` no garantiza un separador concreto: hay que observar el contenido.

#### Guardar nuestra tabla

```python
datos.to_csv("resumen_docente.csv", index=False)
```

Esta celda **no muestra una tabla**: crea un archivo con las cinco columnas actuales de `datos`, incluida `nota_sobre_100`. La ausencia se guarda como campo vacío con esta configuración.

`index=False` evita añadir una columna con las etiquetas 0, 1, 2… No elimina `estudiante`, que sí es una columna de datos.

En Colab, el archivo aparece en el panel de archivos del entorno. Se puede descargar desde allí. No queda automáticamente en Drive por guardar el cuaderno.

### 15. De pandas a NumPy, conservando el significado

Conectamos las dos herramientas. Queremos un array con nota y actividades de los registros cuya nota conocemos, conservando la tabla completa por separado:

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

**Paso a paso:**

1. `dropna` devuelve una tabla sin las filas con ausencias en las columnas indicadas por `subset`. Aquí solo miramos `nota`: A03 no aparece en el resultado.
2. `.copy()` crea una copia independiente, `con_nota`. El original `datos` sigue teniendo seis filas.
3. Los dobles corchetes seleccionan nota y actividades, en ese orden.
4. `to_numpy()` convierte esa selección en array. Hay cinco registros y dos variables: forma `(5, 2)`.

Hemos creado una tabla de trabajo para mostrar la conversión; **no es una regla general de eliminación de ausencias**. La ausencia sigue documentada en el original.

El array ya no conserva identificadores de estudiantes, nombres de columnas ni etiquetas de filas. Sabemos qué significa cada columna porque elegimos el orden. Para utilizarlo después, habría que conservar esa información aparte.

Una matriz numérica puede servir como entrada para ciertos modelos de aprendizaje automático. Esta conversión no determina qué modelo usar, qué predecir ni cómo evaluar su validez: son preguntas posteriores.

### 16. Dudas habituales, con respuesta

**¿Debo ejecutar el código para comprenderlo?** No. Cada ejemplo incluye el resultado y la interpretación. Colab permite reproducirlo, pero la lectura no depende de una cuenta ni de una instalación.

**¿Por qué NumPy si una hoja de cálculo calcula medias?** Permite expresar operaciones dentro de un programa reutilizable. Para una tabla pequeña, una hoja de cálculo puede bastar. Aprendemos arrays porque aparecen en muchos flujos de análisis e IA, no porque una media sencilla exija abandonar otras herramientas.

**¿Por qué pandas si ya tenemos NumPy?** Conserva etiquetas y ofrece operaciones para tablas. Un array suele tener un único tipo de datos para sus elementos; un DataFrame puede contener texto en una columna y números en otra.

**¿Filtrar borra el original?** Las selecciones mostradas producen resultados separados. Añadir `nota_sobre_100` mediante asignación sí modifica `datos`. Hay que distinguir consultar un resultado de asignarlo a un objeto.

**¿Por qué no rellenar la ausencia con la media?** Introduciría un valor estimado y modificaría el conjunto. No recuperaría la nota real ni sería una decisión neutral.

**¿Un espaciado distinto significa un error?** No necesariamente. La alineación y el aspecto de las tablas dependen del entorno. Deben coincidir los valores, las filas seleccionadas y el significado de las operaciones.

### 17. Un mapa para volver a consultar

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

**Representar datos, calcular e interpretar son tareas distintas.** NumPy y pandas ayudan con las dos primeras. Comprender qué representa cada fila, qué falta y qué conclusiones permite el conjunto sigue siendo necesario para usar los resultados con criterio docente.

### Documentación para ampliar

No necesitas consultar estos enlaces para comprender la unidad; permiten profundizar después:

- [NumPy: guía oficial para principiantes](https://numpy.org/doc/stable/user/absolute_beginners.html).
- [pandas: tutoriales oficiales de introducción](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html).
- [pandas: datos ausentes](https://pandas.pydata.org/docs/user_guide/missing_data.html).
- [Google Colab: funcionamiento y almacenamiento](https://research.google.com/colaboratory/faq.html).
