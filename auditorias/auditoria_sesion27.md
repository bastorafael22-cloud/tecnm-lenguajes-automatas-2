# Bitácora de Requerimientos y Auditoría IA — Sesión 27

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Indexación de Arreglos en TAC  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** rafael antonio castillo basto
**Matrícula:** 24531348 
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Cálculo de desplazamientos base + offset.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al desarrollar las funciones identifiqué que uno de los principales problemas era calcular correctamente el desplazamiento de memoria de los arreglos. Para un arreglo unidimensional tuve que multiplicar el índice por el tamaño del elemento. En los arreglos bidimensionales fue necesario realizar primero la operación i * filas + j y posteriormente multiplicar el resultado por el ancho del elemento. También tuve que controlar la numeración de los temporales para evitar repetir nombres y respetar el límite de líneas disponibles en el arreglo. Otro aspecto importante fue comprobar que la dirección base no fuera NULL para evitar generar instrucciones incorrectas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Implementar el cálculo de desplazamientos para arreglos unidimensionales y bidimensionales mediante código TAC. En 1D se multiplica el índice por el ancho del elemento. En 2D se calcula i * filas + j y después se multiplica por el ancho. Los temporales deben numerarse consecutivamente. |
| **Output (O)** | Código modular en C, respetando las firmas de la API y análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 27 de Lenguajes y Autómatas II.
Necesito implementar la indexación de arreglos mediante código
de tres direcciones (TAC) utilizando C99.

Rol:
Actúa como un ingeniero de software especializado en compiladores
y generación de código intermedio.

Especificación:
Implementa las siguientes funciones respetando exactamente
las firmas del archivo api_sesion27.h:

int emitir_acceso(char lineas[][64], int max,
                  const char *base, const char *indice,
                  int ancho, int *temporales);

int emitir_acceso_2d(char lineas[][64], int max,
                     const char *base, const char *i,
                     const char *j, int filas, int ancho,
                     int *temporales);

Requisitos:
1. Para arreglos 1D, calcular el desplazamiento multiplicando
   el índice por el ancho del elemento.
2. Generar la instrucción de lectura indexada usando la base
   del arreglo y el desplazamiento calculado.
3. Para arreglos 2D, calcular primero i * filas + j.
4. Multiplicar el índice lineal por el ancho del elemento.
5. Generar la instrucción de lectura del arreglo utilizando
   el desplazamiento final.
6. Los temporales deben comenzar desde el valor de *temporales.
7. Cada temporal generado debe incrementar el contador.
8. Si la base es NULL, no generar instrucciones y regresar 0.
9. Respetar el máximo de líneas disponibles.
10. No incluir main(), porque el harness proporciona su propio main().
11. El programa debe compilar con:
    gcc -std=c11 -Wall -Wextra -Werror

Output:
Entrega código modular en C y análisis de complejidad
temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion27.h"
#include <stdio.h>
#include <string.h>

int emitir_acceso(char lineas[][64], int max,
                  const char *base, const char *indice,
                  int ancho, int *temporales) {

    if (base == NULL || lineas == NULL || temporales == NULL) {
        return 0;
    }

    if (max < 2) return 0;

    int t0 = *temporales;
    int t1 = t0 + 1;
    *temporales += 2;

    snprintf(lineas[0], 64, "_t%d = %s * %d",
             t0, indice, ancho);

    snprintf(lineas[1], 64, "_t%d = %s[_t%d]",
             t1, base, t0);

    return 2;
}

int emitir_acceso_2d(char lineas[][64], int max,
                     const char *base, const char *i,
                     const char *j, int filas, int ancho,
                     int *temporales) {

    if (base == NULL || lineas == NULL || temporales == NULL) {
        return 0;
    }

    if (max < 4) return 0;

    int t0 = *temporales;
    int t1 = t0 + 1;
    int t2 = t0 + 2;
    int t3 = t0 + 3;

    *temporales += 4;

    snprintf(lineas[0], 64, "_t%d = %s * %d",
             t0, i, filas);

    snprintf(lineas[1], 64, "_t%d = _t%d + %s",
             t1, t0, j);

    snprintf(lineas[2], 64, "_t%d = _t%d * %d",
             t2, t1, ancho);

    snprintf(lineas[3], 64, "_t%d = %s[_t%d]",
             t3, base, t2);

    return 4;
}
```

**Análisis de complejidad:**

- **Complejidad temporal:** O(1), porque ambas funciones generan una cantidad fija de instrucciones, independientemente del tamaño del arreglo.
- **Complejidad espacial auxiliar:** O(1), porque utilizan una cantidad constante de variables temporales y no reservan memoria dinámica.
- **Memoria de salida:** utiliza el arreglo de líneas proporcionado, con un máximo de 64 caracteres por instrucción.
- **Temporales:** la función 1D genera dos temporales y la función 2D genera cuatro temporales.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Arreglos unidimensionales y bidimensionales en TAC, cálculo de desplazamientos, multiplicación por ancho y comprobación de base NULL.

### Comando de compilación

```bash
gcc -std=c11 -Wall -Wextra -Werror \
harness_sesion27_c.c artesano_sesion27_c.c -o test_artesano

./test_artesano
```

### Salida del harness

```text
=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

### Lista de verificación

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> Al revisar el código generado por la IA identifiqué que faltaban algunas validaciones para los apuntadores de los índices. Aunque las funciones comprueban que la dirección base, el arreglo de salida y el contador de temporales no sean NULL, no verifican que los índices sean válidos. Por ejemplo, en emitir_acceso no se comprueba que indice sea diferente de NULL, y en emitir_acceso_2d tampoco se comprueban los apuntadores i y j.
>
> También identifiqué que no se validan valores negativos o inválidos en ancho y filas. Estos casos podrían generar instrucciones TAC incorrectas. Para solucionar esta situación propuse agregar comprobaciones al inicio de las funciones antes de escribir las instrucciones.
>
> El harness permitió comprobar seis situaciones, incluyendo el acceso unidimensional, el acceso bidimensional y el caso donde la base es NULL. Todas las pruebas fueron superadas, aunque sería necesario agregar pruebas adicionales para verificar los índices NULL, dimensiones inválidas y límites de los temporales.

---

**Firma digital:** [Usuario de GitHub]
