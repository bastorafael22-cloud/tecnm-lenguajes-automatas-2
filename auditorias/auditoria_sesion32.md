# Bitácora de Requerimientos y Auditoría IA — Sesión 32

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Asignador directo de temporales a registros.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al realizar el código manualmente tuve dificultad para calcular correctamente los desplazamientos de memoria de cada temporal dentro de la pila. También tuve que validar que el nombre comenzara con la letra t y que los siguientes caracteres fueran números. Otra dificultad fue identificar el orden de los registros de trabajo y controlar los índices que estuvieran fuera del rango permitido para evitar asignaciones incorrectas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
|---|---|
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Utilizar registros de propósito general y asignar desplazamientos de pila a los temporales. |
| **Output (O)** | Código modular en C y análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 32 de Lenguajes y Autómatas II.
Necesito implementar un asignador ingenuo de registros para
un compilador utilizando lenguaje C.

Rol:
Actúa como un ingeniero de software especializado en
sistemas, arquitectura de CPU y compiladores.

Especificación:
Implementa las siguientes funciones:

int slot_temporal(const char *temporal);
const char *registro_de_trabajo(int indice);

La función slot_temporal debe recibir nombres como t0, t1,
t7 y calcular su desplazamiento mediante la fórmula:

-8 * (N + 1)

Cada temporal ocupa 8 bytes.
Si el nombre no comienza con t seguido de dígitos,
debe devolver cero.

La función registro_de_trabajo debe utilizar los siguientes
registros en este orden:
0 = %rax
1 = %rbx
2 = %r10
3 = %r11

Si el índice está fuera del rango permitido, debe devolver
"ninguno".

Respeta las firmas originales, utiliza bibliotecas estándar,
no agregues main() y evita advertencias con -Werror.

Output:
Entrega únicamente el código modular en C y explica
brevemente su complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion32.h"
#include <stdio.h>
#include <stdlib.h>

int slot_temporal(const char *temporal) {
    if (temporal == NULL || temporal[0] != 't') {
        return 0;
    }

    int i = 1;
    if (temporal[i] == '\0') {
        return 0;
    }

    while (temporal[i] != '\0') {
        if (temporal[i] < '0' || temporal[i] > '9') {
            return 0;
        }
        i++;
    }

    int num = atoi(temporal + 1);
    return -8 * (num + 1);
}

const char *registro_de_trabajo(int indice) {
    static const char *registros[] = {
        "%rax", "%rbx", "%r10", "%r11"
    };

    if (indice >= 0 && indice < 4) {
        return registros[indice];
    }

    return "ninguno";
}
```

**Análisis de complejidad:**

- Complejidad temporal: O(n) para `slot_temporal`, porque recorre los caracteres del nombre del temporal. Para `registro_de_trabajo` es O(1), porque accede directamente a una posición de un arreglo.
- Complejidad espacial: O(1), porque utiliza variables locales y un arreglo estático de tamaño fijo.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Mapeo eficiente de registros RAX, RBX.

### Salida del harness

```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

### Lista de comprobación

- [x] Caso base y límites superados sin Crash.
- [x] No se reportaron accesos fuera de límites ni Memory Leaks en las pruebas ejecutadas.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> La IA no contempló completamente los nombres de temporales con formatos incorrectos, por ejemplo, una cadena vacía, un nombre que solamente contenga la letra t o uno que tenga letras mezcladas con números. También se debe considerar que un número demasiado grande puede provocar un desbordamiento al convertirlo mediante atoi() o al calcular el desplazamiento. Para mejorar la solución se agregó una validación de los caracteres y se comprobó que los índices de los registros estuvieran dentro del rango permitido. Las seis pruebas del harness se ejecutaron correctamente y fueron aprobadas.

---

**Firma digital:** [Usuario de GitHub]
