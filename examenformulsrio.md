
¡Perfecto! Vamos a formular un **problema largo**, analizarlo paso a paso, y extraer soluciones en código con explicaciones detalladas. El problema involucrará **manejo de listas, funciones puras, manejo de errores con `Try` y `Option`**, y cálculos útiles.

---

## **Problema: Gestión de notas y manejo de datos en un grupo de estudiantes**

Un grupo de estudiantes está inscrito en un curso, y se nos proporciona una lista de estudiantes con su apellido, nombre, y nota final. Se necesita desarrollar un programa en Scala que realice las siguientes tareas:

1. **Promedio del grupo:** Calcular la nota promedio de todo el grupo.
2. **Nota más alta:** Determinar cuál fue la nota más alta y qué estudiante la obtuvo.
3. **Estudiantes bajo el promedio:** Identificar cuántos estudiantes están por debajo del promedio.
4. **Estudiantes con nota menor a 7:** Obtener los nombres de los estudiantes con notas menores a 7 y el porcentaje que representan del grupo.
5. **Búsqueda segura de notas:** Crear una función que permita buscar la nota de un estudiante dado su apellido y nombre, y devuelva el resultado como un `Option[Double]` (o `None` si no existe).
6. **Gestión de errores:** Incluir una función para calcular de forma segura raíces cuadradas de notas usando `Try`, indicando un error si se intenta calcular la raíz de un número negativo.

---

## **Implementación**

### **Lista de estudiantes y cálculos básicos**

Primero, declaramos nuestra lista de estudiantes y realizamos los cálculos básicos requeridos.

#### Código:
```scala
val estudiantes = List(
  ("Alvarado", "Pablo", 9.0),
  ("Arciniegas", "Elizabeth", 7.2),
  ("Gomez", "Luis", 5.8),
  ("Perez", "Maria", 6.9)
)

// 1. Calcular el promedio del grupo
val promedio = estudiantes.map(_._3).sum / estudiantes.length

// 2. Determinar la nota más alta y el estudiante correspondiente
val notaMaxima = estudiantes.maxBy(_._3) // Devuelve la tupla completa con la mayor nota

// 3. Contar estudiantes bajo el promedio
val estudiantesBajoPromedio = estudiantes.filter(_._3 < promedio).length

// 4. Identificar estudiantes con nota < 7 y su porcentaje
val estudiantesMenor7 = estudiantes.filter(_._3 < 7.0).map(e => s"${e._1} ${e._2}")
val porcentajeMenor7 = (estudiantesMenor7.length.toDouble / estudiantes.length) * 100

println(s"Promedio del grupo: $promedio")
println(s"Nota más alta: ${notaMaxima._3} (${notaMaxima._1} ${notaMaxima._2})")
println(s"Estudiantes bajo el promedio: $estudiantesBajoPromedio")
println(s"Estudiantes con nota < 7: ${estudiantesMenor7.mkString(", ")}")
println(s"Porcentaje de estudiantes con nota < 7: $porcentajeMenor7%")
```

---

### **Búsqueda segura de notas**

Ahora, creamos una función para buscar de manera segura la nota de un estudiante. Si no se encuentra el estudiante, devolvemos `None`.

#### Código:
```scala
def buscarNota(apellido: String, nombre: String): Option[Double] = {
  estudiantes.find(e => e._1 == apellido && e._2 == nombre).map(_._3)
}

// Ejemplo de uso
println(buscarNota("Alvarado", "Pablo")) // Some(9.0)
println(buscarNota("Garcia", "Juan"))    // None
```

---

### **Gestión de errores con `Try`**

Para manejar errores, creamos una función que calcule la raíz cuadrada de una nota de forma segura. Si la nota es negativa, devuelve un error.

#### Código:
```scala
import scala.util.{Try, Success, Failure}

def safeSqrt(x: Double): Try[Double] = {
  if (x < 0) Failure(new IllegalArgumentException("No se puede calcular la raíz cuadrada de un número negativo"))
  else Success(math.sqrt(x))
}

// Ejemplo de uso
safeSqrt(16) match {
  case Success(v) => println(s"Raíz cuadrada: $v")
  case Failure(e) => println(s"Error: ${e.getMessage}")
}

safeSqrt(-9) match {
  case Success(v) => println(s"Raíz cuadrada: $v")
  case Failure(e) => println(s"Error: ${e.getMessage}")
}
```

---

## **Explicación del código**

### **Parte 1: Cálculos básicos**
1. **Promedio del grupo:**
   - Usamos `map(_._3)` para extraer las notas (`_._3` accede al tercer elemento de cada tupla).
   - Luego sumamos las notas con `.sum` y dividimos entre el número total de estudiantes.

2. **Nota más alta:**
   - `maxBy(_._3)` encuentra la tupla con la mayor nota.

3. **Estudiantes bajo el promedio:**
   - `filter(_._3 < promedio)` filtra a los estudiantes con notas menores al promedio.
   - `length` cuenta el total de elementos en esta lista.

4. **Estudiantes con nota < 7:**
   - `filter(_._3 < 7.0)` selecciona los estudiantes con notas menores a 7.
   - `map(e => s"${e._1} ${e._2}")` transforma las tuplas en cadenas con nombres completos.

---

### **Parte 2: Búsqueda segura**
- Usamos `find` para buscar al estudiante con un apellido y nombre específicos.
- Si lo encontramos, aplicamos `map(_._3)` para extraer su nota.
- Si no lo encontramos, devolvemos `None`.

---

### **Parte 3: Gestión de errores con `Try`**
- Creamos una función `safeSqrt` que devuelve un `Try[Double]`:
  - Si el número es negativo, devolvemos un `Failure`.
  - Si es positivo, devolvemos un `Success` con la raíz cuadrada.
- Usamos `match` para manejar las posibles salidas (`Success` o `Failure`).

---

## **Conclusión**
Este ejercicio demuestra cómo trabajar con datos estructurados, manejar errores de forma segura, y usar funciones como `Option`, `Try`, y operaciones sobre listas en Scala. Practica modificando los datos y funciones para dominar estos conceptos antes del examen.

¿Necesitas más ayuda o ejemplos adicionales? 😊
¡Claro! Vamos a analizar cada ejercicio detalladamente para explicar **cada parte del código** y **su propósito**. Esto te ayudará a entender para qué sirve cada "cosita" en Scala.

---

## **Ejercicio 1: Uso práctico de `Option`**
```scala
val numeros = List(1, 2, 3, 4, 5)

def buscarYCuadrado(numero: Int): Option[Int] =
  numeros.find(_ == numero).map(x => x * x)

println(buscarYCuadrado(3))  // Some(9)
println(buscarYCuadrado(10)) // None
```

### Detalle por línea:
1. **`val numeros = List(1, 2, 3, 4, 5)`**:
   - Define una lista inmutable con números enteros del 1 al 5.
   - Una lista es una colección de elementos, como un array, pero inmutable (no puedes modificarla directamente).

2. **`def buscarYCuadrado(numero: Int): Option[Int]`**:
   - Declara una función llamada `buscarYCuadrado` que toma un entero (`numero`) como entrada.
   - Devuelve un `Option[Int]`, que puede ser:
     - `Some(valor)` si el número se encuentra.
     - `None` si el número no está en la lista.

3. **`numeros.find(_ == numero)`**:
   - Busca el primer elemento de la lista que sea igual al `numero`.
   - **`_`**: Representa cada elemento de la lista. Es una forma compacta de escribir funciones anónimas.
   - Devuelve `Some(numero)` si lo encuentra, o `None` si no lo hace.

4. **`.map(x => x * x)`**:
   - Si `find` encuentra un número, `map` aplica una función sobre él.
   - En este caso, la función toma el número `x` y devuelve su cuadrado (`x * x`).
   - Si `find` devuelve `None`, `map` no hace nada.

5. **`println(buscarYCuadrado(3))`**:
   - Llama a la función con el número `3`. Como está en la lista, devuelve `Some(9)`.

6. **`println(buscarYCuadrado(10))`**:
   - Llama a la función con el número `10`. Como no está en la lista, devuelve `None`.

---

## **Ejercicio 2: Manejo seguro de excepciones con `Try`**
```scala
import scala.util.{Try, Success, Failure}
import scala.io.Source

def contarLineas(ruta: String): Try[Int] = Try {
  val fuente = Source.fromFile(ruta)
  try {
    fuente.getLines().size
  } finally {
    fuente.close()
  }
}

contarLineas("archivo.txt") match {
  case Success(lineas) => println(s"Líneas: $lineas")
  case Failure(e) => println(s"Error: ${e.getMessage}")
}
```

### Detalle por línea:
1. **`import scala.util.{Try, Success, Failure}`**:
   - Importa herramientas para manejar errores de manera segura:
     - `Try`: Intenta ejecutar un bloque de código.
     - `Success`: Indica que la operación fue exitosa.
     - `Failure`: Captura excepciones si algo falla.

2. **`import scala.io.Source`**:
   - Importa utilidades para trabajar con archivos (lectura de texto, etc.).

3. **`def contarLineas(ruta: String): Try[Int]`**:
   - Declara una función que recibe una ruta de archivo (`String`) y devuelve un `Try[Int]`.
   - El `Int` representa el número de líneas del archivo.

4. **`val fuente = Source.fromFile(ruta)`**:
   - Abre el archivo especificado en `ruta`. Esto puede fallar si el archivo no existe.

5. **`try { fuente.getLines().size }`**:
   - `fuente.getLines()`: Obtiene las líneas del archivo como un iterador.
   - `.size`: Cuenta cuántas líneas hay.

6. **`finally { fuente.close() }`**:
   - Asegura que el archivo se cierre después de leerlo, incluso si ocurre un error.

7. **`match`**:
   - **`case Success(lineas)`**: Si la operación es exitosa, imprime el número de líneas.
   - **`case Failure(e)`**: Si ocurre un error, imprime el mensaje de la excepción (`e.getMessage`).

---

## **Ejercicio 3: Uso de `Either` para validar datos**
```scala
def validarNumero(numero: Int): Either[String, Int] =
  if (numero > 0) Right(numero)
  else Left("Número no válido: debe ser mayor a 0")

println(validarNumero(5))  // Right(5)
println(validarNumero(-3)) // Left("Número no válido: debe ser mayor a 0")
```

### Detalle por línea:
1. **`def validarNumero(numero: Int): Either[String, Int]`**:
   - Declara una función que devuelve un `Either`.
   - Un `Either` tiene dos posibles valores:
     - `Right(valor)`: Representa un resultado exitoso.
     - `Left(valor)`: Representa un error o resultado alternativo.

2. **`if (numero > 0)`**:
   - Verifica si el número es mayor a 0.

3. **`Right(numero)`**:
   - Devuelve el número como un resultado exitoso.

4. **`Left("Número no válido")`**:
   - Devuelve un mensaje de error si el número no es válido.

5. **`println(validarNumero(5))`**:
   - Llama a la función con `5`, que es válido, y devuelve `Right(5)`.

6. **`println(validarNumero(-3))`**:
   - Llama a la función con `-3`, que no es válido, y devuelve `Left("Número no válido")`.

---

## **Ejercicio 4: Transformaciones con listas**
```scala
val estudiantes = List(
  ("Alvarado", "Pablo", 9.0),
  ("Arciniegas", "Elizabeth", 7.2),
  ("Lopez", "Carlos", 8.5)
)

val nombresAltas = estudiantes.filter(_._3 > 8).map(e => s"${e._1} ${e._2}")
val promedio = estudiantes.map(_._3).sum / estudiantes.length

println(nombresAltas) // List("Alvarado Pablo", "Lopez Carlos")
println(f"Promedio: $promedio%.2f") // Promedio: 8.23
```

### Detalle por línea:
1. **`val estudiantes = List(...)`**:
   - Una lista de tuplas que contiene:
     - Apellido, nombre y calificación del estudiante.

2. **`filter(_._3 > 8)`**:
   - Filtra los estudiantes con calificaciones mayores a 8.
   - **`_._3`**: Selecciona el tercer elemento de cada tupla (la calificación).

3. **`map(e => s"${e._1} ${e._2}")`**:
   - Transforma las tuplas restantes en nombres completos usando interpolación de cadenas (`s`).

4. **`map(_._3).sum / estudiantes.length`**:
   - Obtiene las calificaciones (`_._3`), suma los valores y calcula el promedio.

5. **`f"Promedio: $promedio%.2f"`**:
   - Imprime el promedio con dos decimales (`%.2f`).

---

¿Quieres que desarrolle más ejercicios o enfoque en algún tema en particular? 😊