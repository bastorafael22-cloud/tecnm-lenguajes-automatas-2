# Bitácora de Requerimientos y Auditoría IA — Sesión 26

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** TAC para Llamadas a Funciones  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafal Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Instrucciones `PARAM`, `CALL` y `RETURN`.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al desarrollar las funciones identifiqué que era necesario mantener el orden correcto de los argumentos al generar las instrucciones PARAM. También debía contar únicamente los parámetros que realmente se emitían para que el número indicado en CALL fuera correcto. Otro problema fue controlar el índice del arreglo de líneas para no escribir fuera de los límites establecidos. En las llamadas anidadas, como f(g(x)), fue importante conservar el temporal generado por la llamada interna para utilizarlo como argumento de la llamada externa. Finalmente, tuve que considerar las llamadas sin argumentos y los retornos sin valor.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Implementar la convención de paso de argumentos TAC mediante PARAM, CALL y RETURN. Los argumentos deben emitirse en orden y el contador de CALL debe representar la cantidad real de parámetros emitidos. Las llamadas anidadas deben conservar sus temporales. |
| **Output (O)** | Código en C modular, respetando las firmas de la API, con explicación de la complejidad y manejo de los límites del arreglo. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 26 de Lenguajes y Autómatas II.
Necesito implementar la generación de código intermedio TAC
para llamadas a funciones y retornos utilizando el lenguaje C99.

Rol:
Actúa como un ingeniero de software especializado en compiladores
y generación de código intermedio.

Especificación:
Implementa las siguientes funciones respetando exactamente
las firmas del archivo api_sesion26.h:

int emitir_llamada(char lineas[][64], int max, int *n,
                   const char *funcion, const char *a1,
                   const char *a2, const char *resultado);

void emitir_return(char *dst, int cap, const char *valor);

Requisitos:
1. Cada argumento que no sea NULL debe generar una instrucción PARAM.
2. Los parámetros deben conservar el orden a1 y después a2.
3. La instrucción CALL debe indicar la cantidad real de PARAM emitidos.
4. Si resultado es NULL, CALL no debe asignar un temporal.
5. Las llamadas anidadas como f(g(x)) deben conservar
   el temporal generado por la llamada interna.
6. Las llamadas sin argumentos deben producir CALL con contador 0.
7. Si valor es NULL, emitir_return debe escribir solamente RETURN.
8. Respetar los límites del arreglo y la capacidad del destino.
9. No incluir main(), porque el harness proporciona su propio main().
10. El programa debe compilar con:
    gcc -std=c11 -Wall -Wextra -Werror

Output:
Entrega únicamente el código modular en C y un análisis
de complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion26.h"
#include <stdio.h>
#include <string.h>

int emitir_llamada(char lineas[][64], int max, int *n,
                   const char *funcion, const char *a1,
                   const char *a2, const char *resultado) {

    int params = 0;

    if (a1 != NULL && *n < max) {
        snprintf(lineas[*n], 64, "PARAM %s", a1);
        (*n)++;
        params++;
    }

    if (a2 != NULL && *n < max) {
        snprintf(lineas[*n], 64, "PARAM %s", a2);
        (*n)++;
        params++;
    }

    if (*n < max) {
        if (resultado != NULL && strlen(resultado) > 0) {
            snprintf(lineas[*n], 64, "%s = CALL %s, %d",
                     resultado, funcion, params);
        } else {
            snprintf(lineas[*n], 64, "CALL %s, %d",
                     funcion, params);
        }

        (*n)++;
    }

    return params;
}

void emitir_return(char *dst, int cap, const char *valor) {

    if (valor != NULL && strlen(valor) > 0) {
        snprintf(dst, cap, "RETURN %s", valor);
    } else {
        snprintf(dst, cap, "RETURN");
    }
}
```

**Análisis de complejidad:**

- **Complejidad temporal:** O(1), porque la función procesa como máximo dos argumentos y genera una instrucción CALL.
- **Complejidad espacial auxiliar:** O(1), porque utiliza una cantidad fija de variables y no reserva memoria dinámica.
- **Memoria de salida:** utiliza el arreglo proporcionado por el programa, con un máximo de 64 caracteres por línea.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** llamadas a funciones, parámetros, llamadas anidadas `f(g(x))`, llamadas sin argumentos y retorno con valor.

### Comando de compilación

```bash
gcc -std=c11 -Wall -Wextra -Werror \
harness_sesion26_c.c artesano_sesion26_c.c -o test_artesano

./test_artesano
```

### Salida del harness

```text
=== AUDITORIA SESION 26 - Llamadas, parametros y retorno ===
Caso                               esperado:              obtenido:              resultado
[ 1] PARAM x                            esperado: PARAM x      obtenido: PARAM x      OK
[ 2] PARAM y                            esperado: PARAM y      obtenido: PARAM y      OK
[ 3] CALL con dos argumentos
     esperado: _t0 = CALL f, 2
     obtenido: _t0 = CALL f, 2
     -> OK
[ 4] llamada anidada f(g(x))
     esperado: _t1 = CALL f, 1
     obtenido: _t1 = CALL f, 1
     -> OK
[ 5] CALL sin argumentos
     esperado: _t0 = CALL p, 0
     obtenido: _t0 = CALL p, 0
     -> OK
[ 6] RETURN con valor                   esperado: RETURN _t0   obtenido: RETURN _t0   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion26.md
```

### Lista de verificación

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.
### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> Al revisar el código generado por la IA identifiqué que no incluía validaciones explícitas para los apuntadores NULL ni para capacidades menores o iguales a cero. Por ejemplo, en emitir_llamada se utiliza *n directamente sin comprobar primero que el apuntador sea válido. También en emitir_return se utiliza snprintf sin verificar que dst sea válido y que cap sea mayor que cero.
>
> Para atender este problema, identifiqué la necesidad de agregar validaciones al inicio de ambas funciones. En emitir_llamada se debe comprobar que lineas, n y funcion sean válidos y que el contador se encuentre dentro del límite max. En emitir_return se debe comprobar que dst no sea NULL y que cap sea mayor que cero antes de escribir.
>
> El harness proporcionado comprobó seis situaciones y todas fueron superadas. Sin embargo, esos seis casos no prueban directamente todos los escenarios de apuntadores nulos ni las capacidades inválidas, por lo que deben considerarse pruebas adicionales de robustez.

---

**Firma digital:** [Usuario de GitHub]
