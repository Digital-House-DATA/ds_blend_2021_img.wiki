Autor: [Carlos Pita](https://github.com/memeplex)

# Conceptos básicos

Son *patterns* (patrones) para *matchear* cadenas de caracteres. No pueden matchear cualquier cadena, pero sí un amplio grupo que conforma lo que se denomina lenguajes regulares (de ahí el nombre de expresión regular).

Las expresiones regulares se crean a partir de unas pocas operaciones básicas:

* Yuxtaposición o concatenación: concatenar `a` y `b` nos da la expresión `ab` que matchea `a` seguido de `b`. Ejemplo:
```
re.match("ab", "ab") -> "ab"
re.match("ab", "abc") -> "ab"
re.match("ab", "acb") -> None
```

* Unión o disyunción: unir `a` y `b` nos da la expresión `a|b` que matchea `a` o `b`. A diferencia de la yuxtaposición, donde el orden es esencial, aquí el orden en el que se dan las alternativas es irrelevante. Ejemplo:
```
re.match("a|b", "abc") -> "a"
re.match("a|b", "bac") -> "b"
re.match("a|b", "cab") -> None
```

* Repetición: repetir `a` nos da la expresión `a*` que matchea cero o más repeticiones de `a`. Ejemplo:
```
re.match("a*", "aab") -> "aa"
re.match("a*", "aaaaab") -> "aaaaa"
re.match("a*", "bbb") -> ""  <--- Esto es un match!
```

# Operaciones derivadas

Sobre las operaciones básicas anteriores se pueden definir muchos otros atajos sintácticos (o *shortcuts*), es decir sintaxis conveniente pero no esencial.

Por ejemplo, hay varios operadores derivados de repetición:
* `+`: una o más veces. Podemos definirlo así: `a+` = `aa*`.
* `?`: cero o más veces. Podemos definirlo así: `a?` = `a|`.
* `{n,m}`: entre n y m veces. Podemos definirlo así (para un caso particular): `a{2,5}` = `aaa?a?a?`.
* `{n}`: exactamente n veces. Podemos definirlo así: `a{n}` = `a{n,n}`.

Otros shortcuts muy comunes se usan para definir caracteres alternativos:
* `[abc]` matchea `a` o `b` o `c` y es equivalente a `a|b|c`. Pueden usarlo con cualquier número de caracteres.
* `[a-z]` matchea cualquier carácter alfabético en minúscula, es equivalente a `a|b|c|...|x|y|z`, o bien `[abc...xyz]`. Existen las variantes que cabe esperar: `[A-Z]`, `[0-9]`, y se pueden combinar entre sí, por ejemplo `[a-zA-Z]`.
* `[^abc]` matchea cualquier carácter que no sea ni `a` ni `b` ni `c`. Pueden usarlo con cualquier número de caracteres. La equivalencia de esta expresión es tediosa de presentar en forma explícita acá, pero la idea es simple: `[<lista de todos los caracteres que no son ni a ni b ni c>]`.
* `.` matchea cualquier carácter excepto un salto de línea (hay un caso especial, las expresiones regulares multi-línea, en las cuales matchea *cualquier* carácter, pero no importa mucho a esta altura).
* `\d` matchea cualquier dígito decimal, equivale a `[0-9]`.
* `\s` matchea un espacio en blanco. Esto incluye -por supuesto- un espacio literal, pero también tabs, saltos de línea y otros caracteres "invisibles".

# Asociación y captura

Los paréntesis tienen una doble función:

* Asociación: altera el orden de aplicación de los operadores. Por ejemplo, el operador de repetición `*` se aplica sobre el último carácter: `ab*c` matchea `abbbbc` pero no matchea `ababc`, si quisiéramos matchear la segunda cadena necesitaríamos la expresión `(ab)*c`. Piensen en la expresión algebraica `a * b + c` y en la expresión `a * (b + c)`, este es el papel que cumplen los paréntesis al indicar cómo asociar los operadores (es decir, en qué orden llevar a cabo las operaciones).

* Captura: a veces nos interesa no solo matchear una cadena completa, sino también distinguir subcadenas de la misma que a su vez matchean subpatterns del pattern. Por ejemplo, si quisiéramos separar las coordenadas de un vector expresado en formato `<n>,<m>`, podríamos usar la expresión regular `(\d+),(\d+)` que define dos grupos de captura; tomando un caso concreto, para `200,10` nos devolvería un primer grupo con `200` y un segundo grupo con `10`. Los grupos se numeran de izquierda a derecha según se abren sus respectivos paréntesis izquierdos, comenzando en 1. A veces se suele definir un "pseudo-grupo" 0 que refiere a todo el match; por ejemplo, al match completo `200,10`.

Sobre estos conceptos básicos se definen algunas variaciones:

* Asociación sin captura: la sintaxis `(?:...)` permite definir un grupo que asocia pero no genera un grupo de captura, separando así ambas funciones de los paréntesis. Volviendo al ejemplo de las coordenadas, si solo nos importara la primera, podríamos usar la expresión `(\d+),(?:\d+)` (aunque también funcionaría la expresión anterior, simplemente produciría una captura que vamos a ignorar).

* Captura con nombre: las expresiones regulares pueden complicarse rápidamente con una proliferación de paréntesis. En este caso, en lugar de contar paréntesis uno a uno para encontrar el número de un grupo de captura (que además puede cambiar si se agregan nuevos paréntesis a la expresión), es conveniente asignar un nombre al grupo. La sintaxis que usamos para esto es `(?P<name>...)`. Volviendo nuevamente al ejemplo de las coordenadas, podríamos usar `(?P<x>\d+),(?P<y>\d+)` para capturar las respectivas coordenadas bajo los nombres `x` e `y`.

# Expresiones regulares en python

Todo lo dicho anteriormente vale en python, pero necesitamos funciones a las que pasarles nuestros patterns y nuestras cadenas de caracteres. Estas funciones se definen en el módulo `re`. Veamos algunas de las más importantes:

* `re.match(regex, str)`: produce un match de la expresión regular `regex` sobre la cadena `str`. Si no hay match, devuelve `None`.

* `re.search(regex, str)`: recorre la cadena `str` hasta encontrar el primer match de la expresión regular `regex` y devuelve este match. Si no hay ningún match, devuelve `None`. Esto es diferente a lo que hace `re.match`, por ejemplo `re.match("a", "bca")` no produce ningún match porque la cadena no comienza con `a`, pero `re.search("a", "bca")` intenta primero un match con la cadena `bca`, luego uno con `ca`, finalmente uno con `a`, que es exitoso, y devuelve este match.

* `re.findall(regex, str)`: devuelve una lista con todos los matches (disjuntos, es decir no superpuestos) de la expresión `regex` en la cadena `str`. Si no hay matches, la lista estará vacía.

Es conveniente introducir aquí un nuevo par de operadores que llamamos anclas (*anchors*):

* `^r` ancla la expresión regular r al comienzo de la cadena. Por ejemplo, si bien `re.search("a", "bca")` produce un match, la expresión anclada en `re.search("^a", "bca")` no produce ninguno porque `a` no se encuentra al comienzo de la cadena `bca`. Fíjense que `re.search("^...", "...")` convierte a `re.search` en `re.match`, es otra forma de pensar la relación entre ambas funciones.
* `r$` ancla la expresión regular r al final de la cadena. Ya se pueden imaginar lo que hace.

Naturalmente, podemos combinar ambas anclas: `^r$` exige que la expresión regular matchee el comienzo y el final de la cadena.

Todas las funciones anteriores devuelven objetos de tipo `Match` (o `None` si no hubo match). Algunas métodos importantes de estos objetos son:
* `m.group(n)`: devuelve la captura del grupo n. Si n es 0, devuelve el pseudo-grupo 0, o sea la cadena matcheada completa.
* `m.groups()`: devuelve una tupla con todos los grupos capturados en orden (sin incluir el pseudo-grupo 0).

Es bastante común utilizar secuencias de escape como `\d` y `\s` en expresiones regulares. Muchas de estas secuencias tienen una interpretación especial dentro de un string de python. Para evitar que las secuencias sean interpretadas y no lleguen al motor de expresiones regulares, python provee la sintaxis de "raw string" en todas sus variantes `r"..."`, `r'...'`, `r"""..."""` y `r'''...'''`. Es una práctica común expresar las expresiones regulares como una "raw string", incluso cuando no incluyan ninguna secuencia de escape. Adoptar esta costumbre previene errores sutiles y evita dolores de cabeza.

Pueden consultar la referencia oficial en https://docs.python.org/3/library/re.html.
