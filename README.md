# Prácticas de programación

Ejercicios de iniciación a la programación en **Java**, **pseudocódigo con PSeInt** y **Python**, creados por **Paula de Juan**.

# Autora:

🌐 [Paula de Juan Developer & Big Data y su web CodigoClaro.es](https://codigoclaro.es/)

## 📂 Menú de carpetas

1. [Java](java/) · [ver ejercicios](#-java)
2. [Pseudocódigo con PSeInt](pseudocodigo_pseint/) · [ver ejercicios](#-pseudocódigo-con-pseint)
3. [Python](python/) · [ver ejercicios](#-python)

---

## ☕ Java

Aplicaciones para practicar condicionales, bucles, clases y objetos.

![Ejemplos de algoritmos en Java creados por Paula de Juan](java/img/JavaJavaDo_Paula_de_Juan_Developer_and_Big_Data.png)

| Proyecto | Qué se practica |
|---|---|
| [JavaApp](java/JavaApp/src/javaapp/JavaApp.java) | Comprobar si un usuario es mayor de edad |
| [JavaApp2](java/JavaApp2/JavaApp2/src/javaapp2/JavaApp2.java) | Condiciones encadenadas: qué vehículo se puede conducir según la edad |
| [JavaAppBucle1](java/JavaAppBucle1/JavaAppBucle1/src/javaappbucle1/JavaAppBucle1.java) | Tabla de multiplicar con bucle `while` |
| [JavaAppPOO](java/JavaAppPOO/JavaAppProgramacionOO/src/javaappprogramacionoo/) | Clases y objetos: registro de clientes |
| [Alumnos_centro](java/Java/Alumnos_centro/) | Porcentaje de alumnos de cada sexo en un centro |

**Cómo ejecutarlos:** los proyectos `JavaApp*` se pueden abrir con NetBeans. `Alumnos_centro` se puede compilar y ejecutar desde la terminal (requiere JDK):

```bash
cd java/Java/Alumnos_centro
javac -d out *.java
java -cp out alumnos_centro.Alumnos_Centro
```

---

## 🧩 Pseudocódigo con PSeInt

Algoritmos en pseudocódigo con extensión `.psc`. Para abrirlos y ejecutarlos hace falta [PSeInt](https://pseint.sourceforge.net/).

| Algoritmo | Qué hace |
|---|---|
| [SaberDiploma](pseudocodigo_pseint/SaberDiploma.psc) | Comprueba si se puede acceder a un Grado Superior |
| [algoritmo6_cocineroPaella](pseudocodigo_pseint/algoritmo6_cocineroPaella.psc) | Calcula el coste de una paella según los comensales |
| [asignaturasAlumno](pseudocodigo_pseint/asignaturasAlumno.psc) | Notas por asignatura con arreglos y bucle `Para` |
| [asignaturasAlumnoWhile](pseudocodigo_pseint/asignaturasAlumnoWhile.psc) | El mismo ejercicio con bucle `Mientras` |
| [sumar_numeros_contiguos](pseudocodigo_pseint/sumar_numeros_contiguos.psc) | Suma de números contiguos (en desarrollo) |
| [sumar_numeros_contiguos_pseudocodigo](pseudocodigo_pseint/sumar_numeros_contiguos_pseudocodigo.psc) | Suma de números contiguos con bucle `Para` |
| [sumarNumerosContiguosWhile](pseudocodigo_pseint/sumarNumerosContiguosWhile.psc) | Suma de números contiguos con bucle `Mientras` |
| [tablasMultiplicar](pseudocodigo_pseint/tablasMultiplicar.psc) | Tabla de multiplicar de un número |

---

## 🐍 Python

Programas sencillos para practicar condicionales, bucles, funciones y listas.

![Ejemplos de algoritmos en Python creados por Paula de Juan](python/img/Python_paula_de_juan.png)

| Programa | Qué se practica |
|---|---|
| [algoritmo_examen.py](python/algoritmo_examen.py) | Conversión de euros a rupias |
| [alumnos.py](python/alumnos.py) | Evaluación de calificaciones con `if` / `elif` / `else` |
| [areaCirculo.py](python/areaCirculo.py) | Área del círculo y longitud de la circunferencia |
| [saber_diploma.py](python/saber_diploma.py) | Acceso a Grado Superior de FP |
| [sumar_numeros_contiguos_for.py](python/sumar_numeros_contiguos_for.py) | Suma de números contiguos con `for` |
| [sumar_numeros_contiguos_while.py](python/sumar_numeros_contiguos_while.py) | Suma de números contiguos con `while` |
| [tabla_de_multiplicar.py](python/tabla_de_multiplicar.py) | Tabla de multiplicar |
| [potencias_y_raices.py](python/potencias_y_raices.py) | Potencias y raíces |
| [funcion_sumar.py](python/funcion_sumar.py) | Función con un número variable de argumentos |
| [funciones_con_2_parametros.py](python/funciones_con_2_parametros.py) | Funciones con varios parámetros |
| [parametros_opcionales.py](python/parametros_opcionales.py) | Parámetros opcionales |
| [funciones_para_saludar_diversas_maneras.py](python/funciones_para_saludar_diversas_maneras.py) | Distintas formas de pasar datos a una función |
| [diferentes_operaciones_dif_sintaxis_funciones.py](python/diferentes_operaciones_dif_sintaxis_funciones.py) | Distintas sintaxis de funciones |
| [diferencia_print_con_return.py](python/diferencia_print_con_return.py) | Diferencia entre `print` y `return` |
| [funciones_cadenas_texto.py](python/funciones_cadenas_texto.py) | Longitud de una cadena de texto |
| [variables_locales_y_globales.py](python/variables_locales_y_globales.py) | Ámbito de las variables |
| [manejo_de_listas](python/manejo_de_listas/) | Operaciones básicas con listas |

**Cómo ejecutarlos** (requiere Python 3):

```bash
python python/areaCirculo.py
```

[⬆ Volver al inicio](#prácticas-de-programación)