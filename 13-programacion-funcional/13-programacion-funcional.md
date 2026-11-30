# Programación funcional

## Índice

1. [any, all y sum](#1-any-all-y-sum)
2. [Funciones como objetos](#2-funciones-como-objetos)
3. [lambda](#3-lambda)
4. [map, filter y key](#4-map-filter-y-key)
5. [Funciones de orden superior](#5-funciones-de-orden-superior)
6. [Clausuras y nonlocal](#6-clausuras-y-nonlocal)
7. [functools](#7-functools)
8. [Decoradores](#8-decoradores)

---

## 1. any, all y sum

Reciben un iterable (una lista o, normalmente, una [expresión generadora](../05-iteradores-y-generadores/05-iteradores-y-generadores.md#4-expresiones-generadoras)), y lo **RECORREN** para dar un único resultado.

Con `x = [1, 2, 3]`:

| Regla | Función | Ejemplo |
|---|---|---|
| **AL MENOS UNO** cumple | `any(...)` → `True` si alguno cumple | `any(v > 2 for v in x)` → `True` |
| **TODOS** cumplen | `all(...)` → `True` si todos cumplen | `all(v > 2 for v in x)` → `False` |
| **CUÁNTOS** cumplen | `sum(...)` contando 1 por cada uno | `sum(1 for v in x if v > 1)` → `2` |

## 2. Funciones como objetos

En Python una **función es un OBJETO** (de tipo `function`): se puede **guardar en una variable**, **pasar como argumento** y **devolver** desde otra función, igual que un `int` o una `list`.

Con `def doble(x): return x * 2`:

| Escribes | Qué es | Resultado |
|---|---|---|
| `doble` | **la función** (el objeto), SIN ejecutar | `<function doble at 0x...>` |
| `doble(3)` | **la llamada**: ejecuta la función | `6` |
| `f = doble` | guardar la función en una variable | `f(3)` → `6` |
| `aplicar(doble, 3)` | pasarla como argumento | dentro, `aplicar` hace `doble(3)` |
| `return doble` | devolverla desde otra función | quien la recibe la llama después |

**Type hint `Callable`**:

- **QUÉ ES:** CUALQUIER OBJETO QUE SE PUEDE LLAMAR CON `()`.
- **Importación:** `from collections.abc import Callable`
- **Sintaxis:** `Callable[[QUÉ RECIBE], QUÉ DEVUELVE]`

Doc: [Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)

**Built-in `callable(obj)`** (FUNCIÓN QUE SE EJECUTA, no un type hint): devuelve `True` si `obj` se puede llamar con `()`, y `False` si no. No necesita `import`.

| Escribes | Resultado |
|---|---|
| `callable(doble)` | `True` |
| `callable(doble(3))` | `False` (es `6`, un `int`) |

Doc: [callable](https://docs.python.org/3/library/functions.html#callable)

> **SIN PARÉNTESIS = LA FUNCIÓN; CON PARÉNTESIS = SU RESULTADO.**.

## 3. lambda

Una SOLA **expresión** que crea una **función anónima** (sin nombre).

| Sintaxis | Equivale a |
|---|---|
|`lambda param : cuerpo`| `def nombre(param): cuerpo`|
| `lambda x: x * 2` | `def doble(x): return x * 2` |

Teoría: [ut4_funciones.pdf §3](https://github.com/dforteza/PythonBasics/blob/main/docs/teoria/ut4_funciones.pdf) · Doc: [lambda](https://docs.python.org/3/reference/expressions.html#lambda)

> SOLO **UNA EXPRESIÓN** Y **SIN TYPE HINTS**: SI NECESITAS MÁS, USA `def`.

## 4. map, filter y key

Reciben una **función** (normalmente una lambda) y la aplican a **cada elemento** de un iterable.

Con `x = [3, 1, 2]`:

| Firma | Devuelve | Ejemplo |
|---|---|---|
| `map(function, iterable)` | iterador con `function(elemento)` | `list(map(lambda v: v * 2, x))` → `[6, 2, 4]` |
| `filter(function, iterable)` | iterador con los que dan `True` | `list(filter(lambda v: v > 1, x))` → `[3, 2]` |
| `sorted(iterable, key=None, reverse=False)` | lista nueva ordenada por `key` | `sorted(x, key=lambda v: -v)` → `[3, 2, 1]` |
| `max(iterable, key=None)` / `min(...)` | el elemento con mayor / menor `key` | `max(["sol", "estrella"], key=len)` → `"estrella"` |

Doc: [funciones integradas](https://docs.python.org/3/library/functions.html)

> `map` Y `filter` DEVUELVEN UN **ITERADOR**: `list(...)` PARA VERLO.

> `max` Y `min` DEVUELVEN EL **ELEMENTO**, NO SU `key`.

## 5. Funciones de orden superior

Función que **RECIBE OTRA FUNCIÓN como argumento** y/o **DEVUELVE UNA FUNCIÓN**. Es posible porque en Python las funciones son **ciudadanos de primera clase** (se tratan como cualquier otro objeto, ver [§2](#2-funciones-como-objetos)).

| Tipo | Ejemplo |
|---|---|
| **RECIBE** una función | `map`, `filter`, `sorted(key=...)` ([§4](#4-map-filter-y-key)) |
| **DEVUELVE** una función | la externa de una clausura ([§6](#6-clausuras-y-nonlocal)) |
| **LAS DOS COSAS** | recibe una función y devuelve **otra nueva** que la usa por dentro |

**Ejemplo de LAS DOS COSAS:** con `def doble(x): return x * 2`

```python
def repetir(f):                 # 1. RECIBE una función
    def nueva(x):
        return f(f(x))          # 2. la usa por dentro (f la recuerda: clausura)
    return nueva                # 3. DEVUELVE la función nueva, sin llamarla

cuadruple = repetir(doble)      # cuadruple es una FUNCIÓN
cuadruple(3)                    # 12 → doble(doble(3))
```

**Para qué sirven:**

- **REUTILIZAR**: `repetir` vale para **cualquier** función, no solo para `doble`.
- **COMPONER**: se construyen funciones nuevas **combinando** otras que ya existen, sin reescribirlas.

> LA FUNCIÓN NUEVA DEBE **RECIBIR LOS MISMOS ARGUMENTOS** QUE LA ORIGINAL PARA PODER USARSE EN SU LUGAR.

> `repetir(doble)` **NO EJECUTA** `doble`: SOLO CREA LA FUNCIÓN NUEVA. SE EJECUTA AL LLAMAR `cuadruple(3)`.

## 6. Clausuras y nonlocal

Tres conceptos, cada uno se apoya en el anterior.

**1. LEGB: el ORDEN en que Python BUSCA un nombre al LEERLO.** Es automático, no se escribe nada.

| Ámbito | Dónde está la variable |
|---|---|
| **L**ocal | dentro de la función que se ejecuta, **incluidos sus parámetros** |
| **E**nclosing | en la función que la contiene |
| **G**lobal | en el módulo (el fichero) |
| **B**uilt-in | en Python (`len`, `print`...) |

**2. Clausura**: 
- la FUNCIÓN INTERNA que RECUERDA las variables de su E

```python
def crear_multiplicador(n):
    def multiplicar(x):
        return x * n            # LEE n → LEGB la encuentra en la E
    return multiplicar          # devuelve la función, sin llamarla

doble = crear_multiplicador(2)
doble(5)    # 10 → n = 2 sigue guardado
```

**3. `nonlocal`:** 

- **DECLARACIÓN para ASIGNAR, desde la función interna, una VARIABLE LOCAL DE LA FUNCIÓN QUE LA CONTIENE** (su **E**). 
- Sin ella, se crearía una variable local nueva de la funcion interna (mirar ejemplo)

```python
def crear_interruptor():
    encendido = False

    def pulsar():
        nonlocal encendido      # asigna la de la E, no una nueva
        encendido = not encendido
        return encendido

    return pulsar

luz = crear_interruptor()
luz()   # True
luz()   # False
```

**Qué necesita la función interna:**

| Quiere... | Necesita |
|---|---|
| **LEER** la variable de la E | nada (LEGB) |
| **ASIGNARLA** (`=`, `+=`) | `nonlocal` |
| **CAMBIAR SU CONTENIDO** (`d[k] = v`, `.append()`) | nada: no reasigna la variable |

Teoría: [ut4_funciones.pdf](https://github.com/dforteza/PythonBasics/blob/main/docs/teoria/ut4_funciones.pdf) (LEGB) · Doc: [nonlocal](https://docs.python.org/3/reference/simple_stmts.html#nonlocal)

> SIN `nonlocal`, ASIGNAR CREA UNA **VARIABLE LOCAL NUEVA** → `UnboundLocalError`.

## 7. functools

- Un **módulo de la biblioteca estándar** con herramientas para **FUNCIONES DE ORDEN SUPERIOR**.
- Hay que importarlo: `import functools`.

**1. `reduce`**

- `reduce(function, iterable)` **REDUCE UN ITERABLE A UN ÚNICO VALOR**: aplica `function` de izquierda a derecha, acumulando el resultado.
    - `function` recibe **SIEMPRE 2 PARÁMETROS**: el **ACUMULADO** y el **SIGUIENTE** elemento.

| Iterable | Función | Resultado |
|---|---|---|
| `[1, 2, 3, 4]` | `add` | `10` |
| `["a", "b", "c"]` | `add` | `"abc"` |
| `[[1], [2, 3]]` | `add` | `[1, 2, 3]` |
| `[3, 7, 2]` | `max` | `7` |

Doc: [reduce](https://docs.python.org/3/library/functools.html#functools.reduce)

> LA FUNCIÓN RECIBE **SIEMPRE 2 PARÁMETROS** (ACUMULADO, SIGUIENTE).

> **NO SE LIMITA A NÚMEROS**: VALE CUALQUIER TIPO QUE LA FUNCIÓN SEPA COMBINAR.

> CON UN ITERABLE **VACÍO** → `TypeError`.

**Módulo `operator`**

- Un **módulo de la biblioteca estándar** con **LOS OPERADORES DE PYTHON ESCRITOS COMO FUNCIONES**.

| Operador | Función |
|---|---|
| `a + b` | `add(a, b)` |
| `a - b` | `sub(a, b)` |
| `a * b` | `mul(a, b)` |

Doc: [operator](https://docs.python.org/3/library/operator.html)


**2. `partial`**

- `partial(function, *args, **kwargs)` **CREA UNA FUNCIÓN NUEVA** a partir de otra, con **ALGUNOS ARGUMENTOS YA FIJADOS** (*aplicación parcial*).
- Sirve para sacar, de **UNA FUNCIÓN GENERAL**, **VARIAS ESPECIALIZADAS** sin repetir código.

Con `def saludar(saludo, nombre): return f"{saludo}, {nombre}"`:

| Paso | Código | Qué pasa |
|---|---|---|
| 1. Fijar argumentos | `hola = partial(saludar, "Hola")` | crea `hola`; **NO llama** a `saludar` |
| 2. Llamar a la nueva | `hola("Ana")` | solo pasas **LOS QUE FALTAN** |
| 3. Por dentro | `saludar("Hola", "Ana")` | fijados + nuevos → `"Hola, Ana"` |

Doc: [partial](https://docs.python.org/3/library/functools.html#functools.partial)

> `partial` **NO LLAMA** A LA FUNCIÓN: DEVUELVE **OTRA** QUE QUEDA POR LLAMAR.

**3. `lru_cache`**

- La **MEMOIZACIÓN** es una técnica de optimización: **GUARDAR EL RESULTADO** de cada llamada según sus argumentos y, si se repite **CON LOS MISMOS ARGUMENTOS**, **DEVOLVER EL GUARDADO** en vez de volver a calcularlo.
- `@lru_cache` es un **DECORADOR** que añade memoización a una función (*LRU* = *Least Recently Used*: si se llena, borra el resultado usado hace más tiempo).

```python
@lru_cache
def doble(n):
    print("calculando")
    return n * 2

doble(4)    # imprime "calculando" → 8
doble(4)    # NO imprime → 8 (guardado)
```

| Escribes | Qué hace |
|---|---|
| `doble.cache_info()` | `CacheInfo(hits=1, misses=1, maxsize=128, currsize=1)` |
| `doble.cache_clear()` | vacía la caché |

`hits` = encontradas guardadas · `misses` = calculadas · `maxsize` = máximo guardado · `currsize` = guardadas ahora.

Doc: [lru_cache](https://docs.python.org/3/library/functools.html#functools.lru_cache)

> EN UN *HIT* EL CUERPO **NO SE EJECUTA**.

> COMPENSA EN FUNCIONES **CARAS** QUE SE REPITEN CON LOS MISMOS ARGUMENTOS (P. EJ., RECURSIVAS COMO FIBONACCI).

**4. `singledispatch`**

- `@singledispatch` es un **DECORADOR** que convierte una función en una **FUNCIÓN GENÉRICA**: **UN SOLO NOMBRE CON VARIAS VERSIONES**, y Python **ELIGE CUÁL EJECUTAR SEGÚN EL TIPO DEL PRIMER ARGUMENTO**.
- Es la **SOBRECARGA** de otros lenguajes (C++, Java): **POLIMORFISMO** en una función, sin clases ([tema 08 §6](../08-poo/08-poo.md#6-polimorfismo)).

```python
@singledispatch
def describir(x):           # versión por defecto
    return "otro"

@describir.register
def _(x: int):              # versión para int
    return "entero"

@describir.register
def _(x: str):              # versión para str
    return "texto"

describir(5)      # "entero"
describir("a")    # "texto"
describir(2.5)    # "otro" → float no registrado
```

| Pieza | Qué es |
|---|---|
| `@singledispatch` | crea la función genérica; su cuerpo es la versión **POR DEFECTO** |
| `@describir.register` | añade una versión; el tipo sale del **TYPE HINT** del primer parámetro |
| `_` | nombre que no se usa: siempre se llama `describir(...)` |

Doc: [singledispatch](https://docs.python.org/3/library/functools.html#functools.singledispatch)

> MISMO NOMBRE, **COMPORTAMIENTO DISTINTO SEGÚN EL TIPO**: DECIDE **SOLO** POR EL **PRIMER ARGUMENTO**.

> TIPO **NO REGISTRADO** → VERSIÓN **POR DEFECTO**.

## 8. Decoradores

**1. Definición y sintaxis `@`**

- Un **decorador** es una [función de orden superior](#5-funciones-de-orden-superior) que **RECIBE UNA FUNCIÓN Y DEVUELVE OTRA**. La devuelta **AÑADE COMPORTAMIENTO** a la original **SIN MODIFICAR SU CÓDIGO**.
    - La función devuelta se llama **wrapper** (envoltorio). Es una [clausura](#6-clausuras-y-nonlocal): **RECUERDA** la función original y la llama por dentro.
- La sintaxis `@decorador` encima de un `def` es **AZÚCAR SINTÁCTICO** (una forma abreviada de escribir lo mismo): equivale a `funcion = decorador(funcion)`.

Ejemplo, paso a paso:

```python
def anunciar(func):
    def wrapper():
        print("Antes")
        func()
        print("Después")
    return wrapper

@anunciar
def saludar():
    print("Hola")

saludar()
```

1. `@anunciar` ejecuta `saludar = anunciar(saludar)`.
2. Desde ese momento, el nombre `saludar` apunta al **wrapper**, no a la función original.
3. Llamar a `saludar()` ejecuta el wrapper: imprime `Antes`, `Hola` y `Después`.

Doc: [decorator (glosario)](https://docs.python.org/3/glossary.html#term-decorator)

> `@decorador` **ES LO MISMO QUE** `funcion = decorador(funcion)`.

> EL NOMBRE ORIGINAL **PASA A APUNTAR AL WRAPPER**.

**2. Wrapper con `*args` / `**kwargs`**

- **Problema**: Si el wrapper no tiene parámetros, **SOLO SIRVE PARA FUNCIONES SIN PARÁMETROS**. Si decoras una función que recibe argumentos, al llamarla da `TypeError`.
- **Solución**:
    - `*args` **EMPAQUETA** los argumentos posicionales en una **TUPLA**.
    - `**kwargs` **EMPAQUETA** los argumentos por nombre en un **DICCIONARIO**.
    - En la llamada `func(*args, **kwargs)`, `*` y `**` hacen lo contrario: **DESEMPAQUETAN** la tupla y el diccionario en argumentos.
- Wrapper tiene que **DEVOLVER** el resultado de `func`. Si no, la función decorada devuelve `None`.

Ejemplo, paso a paso:

```python
def anunciar(func):
    def wrapper(*args, **kwargs):
        print("Antes")
        resultado = func(*args, **kwargs)
        print("Después")
        return resultado
    return wrapper

@anunciar
def sumar(a, b):
    return a + b

x = sumar(2, b=3)
```

1. `sumar(2, b=3)` llama al wrapper con `args = (2,)` y `kwargs = {"b": 3}`.
2. El wrapper imprime `Antes` y llama a `func(2, b=3)`, que devuelve `5`.
3. Imprime `Después` y devuelve `5`, así que `x` vale `5`.

Doc: [Listas de argumentos arbitrarios](https://docs.python.org/3/tutorial/controlflow.html#arbitrary-argument-lists)

> `wrapper(*args, **kwargs)` **VALE PARA CUALQUIER FUNCIÓN**, sea cual sea su firma.

> **SIN `return`** EN EL WRAPPER, LA FUNCIÓN DECORADA **DEVUELVE `None`**.

**3. `functools.wraps`**

- **Problema**: la función decorada es el wrapper, así que su nombre (`__name__`) pasa a ser `"wrapper"` y **pierde su docstring**.
- **Solución**: `@wraps(func)` encima del wrapper **COPIA EL NOMBRE Y EL DOCSTRING** de `func`. Se importa con `from functools import wraps`.

```python
def anunciar(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        ...
```

Doc: [wraps](https://docs.python.org/3/library/functools.html#functools.wraps)

> `@wraps(func)` VA **ENCIMA DEL WRAPPER**.

**4. Decorador con parámetros (factoría)**

- Si el decorador necesita **SUS PROPIOS PARÁMETROS** (`@repetir(3)`), hace falta **UNA FUNCIÓN MÁS POR FUERA**: una **factoría**, es decir, una función que **FABRICA Y DEVUELVE EL DECORADOR**.
- Quedan **3 NIVELES**, uno dentro de otro:
    1. **Factoría**: recibe los parámetros (`n`) y devuelve el decorador.
    2. **Decorador**: recibe `func` y devuelve el wrapper.
    3. **Wrapper**: recibe los argumentos y llama a `func`.

Ejemplo, paso a paso:

```python
def repetir(n):
    def decorador(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(n):
                func(*args, **kwargs)
        return wrapper
    return decorador

@repetir(3)
def saludar():
    print("Hola")

saludar()
```

1. `repetir(3)` se ejecuta primero y devuelve `decorador`, que recuerda `n = 3`.
2. `@decorador` hace lo de siempre: `saludar = decorador(saludar)`.
3. `saludar()` ejecuta el wrapper, que imprime `Hola` 3 veces.

> `@repetir(3)` **ES LO MISMO QUE** `saludar = repetir(3)(saludar)`.

> CON PARÁMETROS, **3 NIVELES**; SIN PARÁMETROS, **2**.

**5. Decoradores en clases**

- `@staticmethod` y `@classmethod` son **DECORADORES INTEGRADOS** (built-in): vienen con Python y no hay que importarlos. Se explican en [Métodos de clase y estáticos](../08-poo/08-poo.md#7-métodos-de-clase-y-estáticos).
- Si decoras un **método de instancia** con un decorador propio, **`self` LLEGA AL WRAPPER COMO PRIMER ARGUMENTO**, dentro de `args`.

```python
class Saludo:
    @anunciar
    def hola(self, nombre):
        print("Hola", nombre)

Saludo().hola("Ana")   # en el wrapper: args = (<objeto Saludo>, "Ana")
```

> EN UN MÉTODO, **`args[0]` ES `self`**.
