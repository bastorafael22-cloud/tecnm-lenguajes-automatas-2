# Bitácora de Requerimientos y Auditoría IA — Sesión 31

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Mapeo de TAC a instrucciones mov/add/sub.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al realizar el código manualmente tuve dificultad para interpretar correctamente la sintaxis del cuádruplo TAC y convertir sus operaciones a los mnemónicos correspondientes del ensamblador x86-64. También tuve que considerar el uso de `sscanf()` para separar los operandos, identificar el operador y evitar errores cuando la expresión estaba mal formada. Otra dificultad fue manejar correctamente los números negativos y utilizar los tipos de datos adecuados para realizar las operaciones aritméticas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
|---|---|
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Utilizar sintaxis estándar de ensamblador GNU AT&T para identificar las instrucciones correspondientes a cada operador TAC. Implementar las funciones `mnemonico()` y `ejecutar_tac()`. |
| **Output (O)** | Código modular en C, respetando las firmas establecidas y acompañado de análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 31 de Lenguajes y Autómatas II.
Necesito realizar el mapeo de operaciones TAC a instrucciones
del ensamblador x86-64 utilizando lenguaje C.

Rol:
Actúa como un ingeniero de software especializado en
sistemas, arquitectura de CPU y compiladores.

Especificación:
Implementa las siguientes funciones:

const char *mnemonico(char op);
long ejecutar_tac(const char *tac);

La función mnemonico debe convertir los operadores:
+ en addq
- en subq
* en imulq
Cualquier operador desconocido debe devolver nop.

La función ejecutar_tac debe interpretar expresiones con
el formato tN = A op B, donde los operandos son números
decimales con signo.

Debe realizar las operaciones de suma, resta y multiplicación.
Si el cuádruplo está mal formado debe devolver cero.

Respeta las firmas originales, utiliza bibliotecas estándar,
no agregues main() y evita advertencias con -Werror.

Output:
Entrega únicamente el código modular en C y explica
brevemente su complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion31.h"
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default:  return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    char var_name[64];
    long val1 = 0;
    long val2 = 0;
    char operator_char = '\0';

    if (sscanf(tac, "%63s = %ld %c %ld",
               var_name, &val1, &operator_char, &val2) == 4) {
        if (operator_char == '+') return val1 + val2;
        if (operator_char == '-') return val1 - val2;
        if (operator_char == '*') return val1 * val2;
    }

    return 0;
}
```

**Análisis de complejidad:**

- Complejidad temporal: O(n), donde n representa la longitud de la cadena TAC que se analiza.
- Complejidad espacial: O(1), porque se utilizan variables y un arreglo de tamaño fijo para almacenar los datos.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Ejecución de operaciones aritméticas en CPU.

### Salida del harness

```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

### Lista de comprobación

- [x] Caso base y límites superados sin Crash.
- [x] No se reportaron accesos fuera de límites ni Memory Leaks en las pruebas ejecutadas.
- [x] La complejidad teórica coincide con la implementación.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> La IA no contempló completamente algunos casos de entrada incorrecta, como una cadena TAC nula, un operador desconocido dentro de una expresión o una expresión con formato incompleto. También se debe considerar que `sscanf()` comprueba la cantidad de elementos leídos, pero no garantiza por sí solo que toda la cadena tenga una sintaxis válida. Para mejorar la solución se puede agregar una validación de la entrada antes de procesarla y verificar que el operador sea uno de los permitidos. Las seis pruebas del harness proporcionado se ejecutaron correctamente y todas fueron aprobadas.

---

**Firma digital:** [Usuario de GitHub]
