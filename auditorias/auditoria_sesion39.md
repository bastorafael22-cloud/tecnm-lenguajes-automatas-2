# Bitácora de Requerimientos y Auditoría IA — Sesión 39

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness).

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Inspección de tiempos y fugas de memoria.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> El primer reto fue calcular cuántos bloques de arena cubren N objetos con redondeo hacia arriba sin que la expresión `(objetos + objetos_por_bloque - 1)` se salga del tipo `int` en los extremos del rango.
>
> Para `fugas_en_log()` fue indispensable trabajar sobre una copia de la cadena con `strdup()`: `strtok()` modifica el búfer original y la función recibe `const char *`. Hay que comprobar tanto el puntero de entrada como el resultado de la reserva, y liberar la copia en todos los caminos de salida para no provocar justo la fuga de memoria que la función pretende detectar.
>
> También identifiqué la semántica de los casos borde: una liberación `f` sin reserva previa, un token desconocido o un registro nulo deben terminar en `-1`, mientras que una cadena vacía representa balance cero.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Funciones de inspección de memoria sin fugas ni desbordamientos, con validación de entradas límite. |
| **Output (O)** | Código modular en C que implemente `bloques_arena()` y `fugas_en_log()`, respetando las firmas del contrato y compilando sin advertencias. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy desarrollando un compilador en C para la materia Lenguajes
y Autómatas II. Necesito dos funciones de inspección de tiempos
y fugas de memoria que se integrarán a una bitácora de auditoría.

ROL:
Actúa como un ingeniero de software especializado en C y en
análisis de memoria de bajo nivel.

ESPECIFICACIÓN:
Implementa exactamente estas firmas de api_sesion39.h:

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

bloques_arena debe devolver cuántos bloques de tamaño `bloque`
se necesitan para almacenar `objetos` elementos de `tamano`
bytes, redondeando hacia arriba. Si algún parámetro no es
positivo, o si un objeto no cabe en un bloque, devuelve 0.

fugas_en_log debe leer una cadena con tokens separados por
espacios: "m" incrementa el balance de reservas y "f" lo
decrementa. Devuelve el balance final, o -1 si:
- la cadena es NULL,
- aparece un token distinto de "m" y "f",
- aparece un "f" sin reserva previa.

Considera además:
- No modificar la cadena recibida (usa copia si es necesario).
- Liberar toda la memoria dinámica en todos los caminos.
- Manejar cadenas vacías o con solo espacios.
- La función no debe usar memoria dinámica más allá de la copia.

OUTPUT:
Entrega código C modular, sin función main(), compatible con
api_sesion39.h y compilable con:

gcc -std=c11 -Wall -Wextra -Werror

Respeta las firmas originales y evita bibliotecas no estándar.
```

---

## 3. Código Devuelto por el Modelo

```c
/* ia_sesion39_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion39.h. No puede traer main().
 */
#define _DEFAULT_SOURCE
#include "api_sesion39.h"
#include <string.h>
#include <stdlib.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0 || tamano <= 0 || bloque <= 0) {
        return 0;
    }
    int objetos_por_bloque = bloque / tamano;
    if (objetos_por_bloque <= 0) {
        return 0;
    }
    return (objetos + objetos_por_bloque - 1) / objetos_por_bloque;
}

int fugas_en_log(const char *log) {
    if (log == NULL) return -1;
    char *dup = strdup(log);
    if (!dup) return -1;

    int count = 0;
    char *token = strtok(dup, " ");
    while (token != NULL) {
        if (strcmp(token, "m") == 0) {
            count++;
        } else if (strcmp(token, "f") == 0) {
            count--;
            if (count < 0) {
                free(dup);
                return -1;
            }
        } else {
            free(dup);
            return -1;
        }
        token = strtok(NULL, " ");
    }
    free(dup);
    return count;
}
```

### Explicación del funcionamiento

**Función `bloques_arena()`**

Divide el tamaño del bloque entre el tamaño del elemento para obtener cuántos objetos caben en cada bloque y redondea hacia arriba la división `objetos / objetos_por_bloque`. Los parámetros no positivos y el caso de objeto más grande que el bloque devuelven 0.

**Función `fugas_en_log()`**

Valida el puntero de entrada, copia la cadena con `strtok()` para no modificar el original y recorre los tokens: `m` incrementa el balance y `f` lo decrementa. Cualquier token desconocido o una liberación sin reserva previa termina en `-1`. La copia se libera en todos los caminos de salida.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Seis casos del harness (redondeo de bloques y balance del bitácora) más catorce comprobaciones complementarias fuera de la batería.

### Salida del harness

**Prueba de la implementación manual (`artesano_sesion39_c.c`):**

```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

**Prueba de la implementación IA (`ia_sesion39_c.c`):**

```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

**Resultado de la auditoría:**

La implementación manual (`artesano_sesion39_c.c`) y la implementación de IA (`ia_sesion39_c.c`) superaron las seis pruebas del harness; ambas terminaron con 6/6 y `TODO EN VERDE`.

### Comprobaciones complementarias (fuera de la batería del harness)

**Implementación manual con la corrección de la auditoría: 14/14.**

```text
=== COMPROBACIONES COMPLEMENTARIAS SESION 39 ===
bloques_arena(0, 0, 0)                     esperado: 0            obtenido: 0            OK
bloques_arena(-5, 32, 4096)                esperado: 0            obtenido: 0            OK
bloques_arena(10, 32, 10)                  esperado: 0            obtenido: 0            OK
bloques_arena(7, 32, 64)                   esperado: 4            obtenido: 4            OK
bloques_arena(INT_MAX, 1, 1)               esperado: 2147483647   obtenido: 2147483647   OK
bloques_arena(INT_MAX, 1, 2)               esperado: 1073741824   obtenido: 1073741824   OK
fugas_en_log(NULL)                         esperado: -1           obtenido: -1           OK
fugas_en_log("")                           esperado: 0            obtenido: 0            OK
fugas_en_log("   ")                        esperado: 0            obtenido: 0            OK
fugas_en_log("m")                          esperado: 1            obtenido: 1            OK
fugas_en_log("m f f")                      esperado: -1           obtenido: -1           OK
fugas_en_log("x")                          esperado: -1           obtenido: -1           OK
fugas_en_log("mm")                         esperado: -1           obtenido: -1           OK
fugas_en_log("m  f")                       esperado: 0            obtenido: 0            OK
```

**Implementación IA: 13/14**, con una falla detectada por la auditoría:

```text
bloques_arena(INT_MAX, 1, 2)               esperado: 1073741824   obtenido: -1073741824  FALLA
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La IA omitió el desbordamiento con signo en el redondeo de `bloques_arena()`: con `objetos` cercanos a `INT_MAX`, la expresión `(objetos + objetos_por_bloque - 1)` se desborda en `int` antes de dividir y el resultado pierde el signo.
>
> El harness no lo cubre porque sus casos usan valores pequeños. La falla quedó evidenciada en la complementaria `bloques_arena(2147483647, 1, 2)`, que devolvía `-1073741824` en lugar de `1073741824`.
>
> Lo solucioné en la implementación manual realizando el cómputo en 64 bits (`(long long)objetos + objetos_por_bloque - 1`) antes de convertir el resultado a `int`. Después de la corrección, el harness volvió a terminar en 6/6 y las catorce comprobaciones complementarias quedaron en 14/14.
>
> La propuesta de IA conserva la fórmula original en `int`; no fue necesario modificarla para superar el harness, pero queda documentada como deuda técnica corregida en el artesano.

---

**Firma digital:** bastorafael22-cloud
