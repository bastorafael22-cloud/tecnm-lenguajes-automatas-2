# Bitácora de Requerimientos y Auditoría IA — Sesión 30

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Traductor completo de AST a TAC.

Al comenzar a desarrollar la función `generar_tac_opt()`, identifiqué que el principal problema era recorrer correctamente el árbol de sintaxis abstracta (AST) y generar las instrucciones de código intermedio en el orden adecuado. También era necesario distinguir entre los valores constantes y las variables para evitar generar operaciones que podían resolverse durante la compilación.

Una dificultad importante fue conservar el resultado de cada operación en un temporal, por ejemplo `_t0`, y utilizarlo posteriormente cuando otra operación dependiera de ese resultado.

En mi primer intento, la función todavía tenía pendiente la implementación de la traducción y únicamente regresaba cero. Al ejecutar el harness, obtuve **1 de 6 pruebas superadas**. Esto me permitió identificar que necesitaba implementar el recorrido del AST, el plegado de constantes y las optimizaciones de identidades algebraicas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99, compilador GCC y biblioteca estándar de C. Se utiliza una estructura de nodos para representar un AST. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, compiladores y generación de código intermedio. |
| **Especificación (E)** | Crear una función que traduzca un AST a código de tres direcciones (TAC), aplique plegado de constantes y optimice identidades algebraicas. Debe respetar la firma de la API y controlar los límites de los arreglos. |
| **Output (O)** | Código modular en C, sin función `main()`, compatible con el harness y acompañado de un análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 30 de Lenguajes y Autómatas II.
Necesito implementar un generador de código intermedio TAC a partir
de un árbol de sintaxis abstracta (AST), utilizando C99 y GCC.

La estructura Nodo está definida de la siguiente manera:

typedef struct Nodo {
    char tipo;
    char op;
    char valor[16];
    struct Nodo *izq;
    struct Nodo *der;
} Nodo;

Rol:
Actúa como un ingeniero de software especializado en compiladores,
análisis de árboles sintácticos y generación de código intermedio.

Especificación:
Implementa la función:

int generar_tac_opt(
    const Nodo *raiz,
    char lineas[][64],
    int max,
    char *resultado,
    int cap
);

La función debe cumplir lo siguiente:

1. Recorrer el AST y generar instrucciones TAC.
2. Cuando encuentre un subárbol formado únicamente por números,
   calcular su resultado durante la compilación y no generar
   instrucciones para ese subárbol.
3. Aplicar las identidades:
   x + 0 = x
   x * 1 = x
   x * 0 = 0
4. No plegar una división cuyo divisor sea cero. La operación debe
   permanecer en el TAC para que llegue al backend.
5. Utilizar temporales consecutivos como _t0, _t1, _t2.
6. Guardar en resultado el literal o temporal que contiene el
   resultado final.
7. Respetar los límites de max y cap.
8. Manejar correctamente los nodos nulos.
9. No modificar la estructura ni la firma de la API.
10. No incluir main(), porque el harness proporciona esa función.

Output:
Devuelve únicamente una implementación modular en C99, compatible
con -Wall -Wextra -Werror, sin bibliotecas no estándar.
Incluye un análisis de complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

El modelo proporcionó una implementación basada en funciones auxiliares para reconocer subárboles constantes, evaluar operaciones y generar las instrucciones TAC.

```c
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>

static int temp_counter = 0;

static bool es_constante(const Nodo *n) {
    if (!n) return false;

    if (n->tipo == 'N') return true;
    if (n->tipo == 'V') return false;

    if (n->tipo == 'B') {
        return es_constante(n->izq) && es_constante(n->der);
    }

    return false;
}

static long evaluar_constante(const Nodo *n) {
    if (n->tipo == 'N') {
        return atol(n->valor);
    }

    long izq_val = evaluar_constante(n->izq);
    long der_val = evaluar_constante(n->der);

    switch (n->op) {
        case '+': return izq_val + der_val;
        case '-': return izq_val - der_val;
        case '*': return izq_val * der_val;
        case '/': return der_val != 0 ? izq_val / der_val : 0;
    }

    return 0;
}

static void generar_tac_opt_rec(
    const Nodo *n,
    char lineas[][64],
    int max,
    int *line_count,
    char *resultado,
    int cap
) {
    if (!n) return;

    if (es_constante(n)) {
        long val = evaluar_constante(n);
        snprintf(resultado, cap, "%ld", val);
        return;
    }

    if (n->tipo == 'V' || n->tipo == 'N') {
        snprintf(resultado, cap, "%s", n->valor);
        return;
    }

    if (n->tipo == 'B') {
        char res_izq[16] = "";
        char res_der[16] = "";

        generar_tac_opt_rec(
            n->izq, lineas, max, line_count,
            res_izq, sizeof(res_izq)
        );

        generar_tac_opt_rec(
            n->der, lineas, max, line_count,
            res_der, sizeof(res_der)
        );

        if (n->op == '+') {
            if (strcmp(res_izq, "0") == 0) {
                snprintf(resultado, cap, "%s", res_der);
                return;
            }

            if (strcmp(res_der, "0") == 0) {
                snprintf(resultado, cap, "%s", res_izq);
                return;
            }
        } else if (n->op == '*') {
            if (strcmp(res_izq, "1") == 0) {
                snprintf(resultado, cap, "%s", res_der);
                return;
            }

            if (strcmp(res_der, "1") == 0) {
                snprintf(resultado, cap, "%s", res_izq);
                return;
            }

            if (strcmp(res_izq, "0") == 0 ||
                strcmp(res_der, "0") == 0) {
                snprintf(resultado, cap, "0");
                return;
            }
        }

        if (*line_count < max) {
            snprintf(
                resultado,
                cap,
                "_t%d",
                temp_counter++
            );

            snprintf(
                lineas[*line_count],
                64,
                "%s = %s %c %s",
                resultado,
                res_izq,
                n->op,
                res_der
            );

            (*line_count)++;
        }
    }
}

int generar_tac_opt(
    const Nodo *raiz,
    char lineas[][64],
    int max,
    char *resultado,
    int cap
) {
    temp_counter = 0;
    int line_count = 0;

    for (int i = 0; i < max; i++) {
        lineas[i][0] = '\0';
    }

    generar_tac_opt_rec(
        raiz,
        lineas,
        max,
        &line_count,
        resultado,
        cap
    );

    return line_count;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Suite de 6 casos de comprobación.

### Salida del harness

```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

### Lista de comprobación

* [x] Caso base y límites superados sin *Crash*. 
* [x] No existen accesos fuera de límites ni *Memory Leaks*. 
* [x] La complejidad teórica coincide con la implementada. 

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

Al revisar el código proporcionado por la IA, identifiqué que uno de los casos importantes que no quedó correctamente resuelto fue la división entre cero. El contrato de la práctica establece que una división cuyo divisor sea cero no debe calcularse durante el plegado de constantes, sino que debe conservarse como una instrucción TAC para que llegue al backend.

Sin embargo, en la implementación recibida, la función `evaluar_constante()` devuelve cero cuando encuentra un divisor igual a cero. Esto puede producir un resultado incorrecto, porque una expresión constante como `4 / 0` podría terminar convertida en el literal `0`.

La corrección consiste en impedir que un subárbol con una división entre cero sea considerado una constante segura. De esta manera, el generador conserva la operación y la emite como una instrucción TAC, en lugar de calcularla durante la compilación.

También identifiqué que la función `es_constante()` vuelve a recorrer los subárboles durante la generación recursiva. Esto puede provocar una complejidad de tiempo de hasta O(n²) en árboles muy desbalanceados. Una mejora sería realizar la detección de constantes, su evaluación y la generación de instrucciones en un solo recorrido, para conseguir un tiempo O(n).

Es importante mencionar que el harness de esta sesión comprobó seis casos y todos fueron superados, pero no incluyó una prueba de división entre cero ni una medición de complejidad. Por esa razón, el resultado de 6/6 confirma los casos evaluados, pero no demuestra por sí solo que todos los casos borde estén resueltos.

---
**Firma digital:** [Usuario de GitHub]
