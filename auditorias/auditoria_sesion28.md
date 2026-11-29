# Bitácora de Requerimientos y Auditoría IA — Sesión 28

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafal Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Plegado y simplificación de constantes.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al realizar la implementación manual identifiqué que el principal problema era reconocer cuándo una expresión podía simplificarse durante la compilación. Fue necesario comprobar que los dos operandos fueran números enteros completos antes de realizar las operaciones matemáticas. También tuve que considerar las identidades algebraicas, como x + 0, x * 1 y x * 0, para reducir instrucciones innecesarias. Otro problema importante fue controlar la división entre cero, ya que no debe realizarse el cálculo y se debe conservar la expresión original. Finalmente, utilicé snprintf para generar la instrucción TAC respetando la capacidad del destino.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Realizar reducción estática durante la compilación mediante plegado de constantes e identidades algebraicas, conservando las operaciones que no puedan simplificarse y evitando la división entre cero. |
| **Output (O)** | Código modular en C y análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 28 de Lenguajes y Autómatas II.
Necesito implementar una función de optimización local mediante
plegado de constantes (Constant Folding) utilizando C99.

Rol:
Actúa como un ingeniero de software especializado en compiladores
y optimización de código intermedio.

Especificación:
Implementa la siguiente función respetando exactamente
la firma del archivo api_sesion28.h:

void plegar(char *dst, int cap, const char *res,
            const char *op, const char *a, const char *b);

Requisitos:
1. Detectar si los operandos son números enteros completos.
2. Calcular operaciones entre constantes: suma, resta,
   multiplicación y división.
3. Aplicar identidades algebraicas:
   x + 0 = x
   0 + x = x
   x - 0 = x
   x * 1 = x
   1 * x = x
   x * 0 = 0
   0 * x = 0
4. Si los operandos no son constantes, conservar la operación.
5. Si el divisor es cero, no realizar la división y conservar
   la instrucción original.
6. Utilizar snprintf para escribir el resultado.
7. Respetar la capacidad del destino.
8. No incluir main(), porque el harness proporciona su propio main().
9. Compilar con:
   gcc -std=c11 -Wall -Wextra -Werror

Output:
Entrega código modular en C y análisis de complejidad
temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion28.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <stdbool.h>

static bool es_entero_valido(const char *str, int *val) {
    if (str == NULL || *str == '\0') {
        return false;
    }

    char *endptr;
    long lval = strtol(str, &endptr, 10);

    if (*endptr != '\0') {
        return false;
    }

    *val = (int)lval;
    return true;
}

void plegar(char *dst, int cap, const char *res,
            const char *op, const char *a, const char *b) {

    int val_a, val_b;

    bool es_a_num = es_entero_valido(a, &val_a);
    bool es_b_num = es_entero_valido(b, &val_b);

    /* CASO 1: Plegado de constantes */
    if (es_a_num && es_b_num) {

        if (strcmp(op, "+") == 0) {
            snprintf(dst, cap, "%s = %d",
                     res, val_a + val_b);
            return;

        } else if (strcmp(op, "-") == 0) {
            snprintf(dst, cap, "%s = %d",
                     res, val_a - val_b);
            return;

        } else if (strcmp(op, "*") == 0) {
            snprintf(dst, cap, "%s = %d",
                     res, val_a * val_b);
            return;

        } else if (strcmp(op, "/") == 0) {

            if (val_b == 0) {
                snprintf(dst, cap, "%s = %s / %s",
                         res, a, b);
                return;
            }

            snprintf(dst, cap, "%s = %d",
                     res, val_a / val_b);
            return;
        }
    }

    /* CASO 2: Identidades algebraicas */
    if (strcmp(op, "+") == 0) {

        if (es_b_num && val_b == 0) {
            snprintf(dst, cap, "%s = %s", res, a);
            return;
        }

        if (es_a_num && val_a == 0) {
            snprintf(dst, cap, "%s = %s", res, b);
            return;
        }

    } else if (strcmp(op, "-") == 0) {

        if (es_b_num && val_b == 0) {
            snprintf(dst, cap, "%s = %s", res, a);
            return;
        }

    } else if (strcmp(op, "*") == 0) {

        if (es_b_num && val_b == 1) {
            snprintf(dst, cap, "%s = %s", res, a);
            return;
        }

        if (es_a_num && val_a == 1) {
            snprintf(dst, cap, "%s = %s", res, b);
            return;
        }

        if ((es_b_num && val_b == 0) ||
            (es_a_num && val_a == 0)) {
            snprintf(dst, cap, "%s = 0", res);
            return;
        }
    }

    /* CASO 3: Conservar la instrucción original */
    snprintf(dst, cap, "%s = %s %s %s",
             res, a, op, b);
}
```

**Análisis de complejidad:**

- **Complejidad temporal:** O(n), donde n representa la longitud de las cadenas de los operandos y del resultado, debido a la lectura de los números con strtol y la escritura con snprintf.
- **Complejidad espacial auxiliar:** O(1), porque utiliza variables locales y no reserva memoria dinámica.
- **Memoria de salida:** utiliza el espacio proporcionado por dst y respeta la capacidad indicada mediante cap.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Simplificación de expresiones constantes, identidades algebraicas y división entre cero.

### 4.1 Salida del harness — Fase 1: El Artesano (Código Manual)

**Comando de compilación:**

```bash
gcc -std=c11 -Wall -Wextra -Werror \
harness_sesion28_c.c artesano_sesion28_c.c -o test_artesano

./test_artesano
```

**Salida obtenida:**

```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

### 4.2 Salida del harness — Fase 2: El Científico (Código IA)

**Comando de compilación:**

```bash
gcc -std=c11 -Wall -Wextra -Werror \
harness_sesion28_c.c ia_sesion28_c.c -o test_ia

./test_ia
```

**Salida obtenida:**

```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

### Lista de verificación

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> Al revisar el código generado por la IA identifiqué que faltaban algunas validaciones para entradas incorrectas y operaciones con números fuera del rango permitido para el tipo int. La función utiliza strtol para convertir las cadenas, pero no comprueba si el valor está fuera del rango de int ni verifica los posibles errores de conversión.
>
> También observé que no se validan los apuntadores dst, res y op antes de utilizarlos, ni se comprueba que cap sea mayor que cero. Otro caso importante es el desbordamiento aritmético que puede producirse al sumar, restar o multiplicar números enteros muy grandes.
>
> Para mejorar la implementación se deben agregar comprobaciones de límites, validar los apuntadores y controlar los errores de conversión antes de realizar las operaciones. También es necesario evitar el caso especial de división INT_MIN entre -1.
>
> El harness comprobó seis situaciones y todas fueron superadas, incluyendo la división entre cero. Sin embargo, no evaluó directamente los apuntadores NULL, los valores fuera del rango de int ni el desbordamiento aritmético, por lo que sería necesario agregar pruebas adicionales para verificar esos casos.

---

**Firma digital:** [Usuario de GitHub]
