# Bitácora de Requerimientos y Auditoría IA — Sesión 40

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness).

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Compilador Modular Funcional Completo.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> El primer reto fue distinguir `return` como palabra completa: `return_value` debe leerse como variable y no como sentencia de retorno. La comparación tiene que hacerse contra el identificador ya leído, no contra el texto crudo.
>
> La tabla de variables es acotada (16 entradas de 16 bytes): hay que comprobar la capacidad antes de insertar y terminar con resultado 0 si se excede, al igual que si el identificador de asignación supera los 15 caracteres. La lectura silenciosa con truncamiento produciría nombres fantasma.
>
> También identifiqué que la reasignación debe actualizar la entrada existente en lugar de agregar una duplicada, porque `buscar()` devuelve la primera coincidencia y una copia vieja enmascararía el valor nuevo.
>
> Finalmente, entre sentencias hay que saltar espacios con `saltar()` antes de leer el siguiente identificador; sin ese salto el programa se termina en la segunda sentencia. El primer `return` detiene la ejecución de inmediato y las variables sin asignación se evalúan como cero.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Intérprete de sentencias con tabla acotada de variables, sin fugas ni desbordamientos, que respeta el contrato de `api_sesion40.h`. |
| **Output (O)** | Código modular en C que implemente `ejecutar_programa()`, respetando la firma y compilando sin advertencias. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy desarrollando un compilador en C para la materia Lenguajes
y Autómatas II. Necesito la función ejecutora de un intérprete
mínimo de variables enteras que se integre al harness de la
sesión 40.

ROL:
Actúa como un ingeniero de software especializado en C,
compiladores e intérpretes de lenguajes.

ESPECIFICACIÓN:
Implementa exactamente esta firma de api_sesion40.h:

long ejecutar_programa(const char *fuente);

El programa fuente contiene sentencias separadas por ";" de dos
formas:

  nombre = expresion;
  return expresion;

Donde expresión es como máximo un operador binario (+, - o *)
entre dos átomos, y un átomo es un entero con signo opcional o
una variable previamente asignada. Las variables no asignadas
valen 0.

Reglas:
- Tabla local de máximo 16 variables; si se excede, devuelve 0.
- Identificadores de máximo 15 caracteres; si se excede, devuelve 0.
- "return" es palabra completa: return_value es una variable.
- Reasignar una variable actualiza su entrada existente.
- El primer "return" termina la ejecución de inmediato.
- Si no hay return, el resultado es 0.
- Saltar espacios en blanco entre sentencias y después de ";".
- Una fuente NULL o vacía devuelve 0.
- No usar memoria dinámica.

OUTPUT:
Entrega código C modular, sin función main(), compatible con
api_sesion40.h y compilable con:

gcc -std=c11 -Wall -Wextra -Werror

Respeta la firma original y evita bibliotecas no estándar.
```

---

## 3. Código Devuelto por el Modelo

```c
/* ia_sesion40_c.c - Fase 2: El Científico
 *
 * Propuesta devuelta por el modelo para la Sesion 40, con la MISMA firma
 * que declara api_sesion40.h. No trae main().
 */
#include "api_sesion40.h"
#include <ctype.h>
#include <string.h>

static const char *saltar(const char *p) {
    while (*p == ' ' || *p == '\t' || *p == '\n' || *p == '\r') p++;
    return p;
}

static int es_ident(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

static long valor_de(const char *nombre, const Variable *vars, int n) {
    for (int i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) return vars[i].valor;
    }
    return 0;
}

/* Lee un entero con signo o una variable; deja *q en el primer char no leido. */
static long leer(const char *q, const Variable *vars, int n, const char **q2) {
    q = saltar(q);
    long signo = 1;
    if (*q == '-') {
        signo = -1;
        q++;
    } else if (*q == '+') {
        q++;
    }

    long v = 0;
    if (*q >= '0' && *q <= '9') {
        while (*q >= '0' && *q <= '9') {
            v = v * 10 + (*q - '0');
            q++;
        }
    } else if (es_ident(*q)) {
        char nom[16];
        int i = 0;
        while (es_ident(*q)) {
            if (i < 15) nom[i++] = *q;
            q++;
        }
        nom[i] = '\0';
        v = valor_de(nom, vars, n);
    }
    *q2 = q;
    return signo * v;
}

static long expresion(const char *q, const Variable *vars, int n, const char **q2) {
    long a = leer(q, vars, n, &q);
    q = saltar(q);
    if (*q == '+' || *q == '-' || *q == '*') {
        char op = *q;
        q++;
        long b = leer(q, vars, n, &q);
        if (op == '+') a += b;
        else if (op == '-') a -= b;
        else a *= b;
    }
    *q2 = q;
    return a;
}

long ejecutar_programa(const char *fuente) {
    Variable vars[16];
    int nv = 0;

    if (fuente == NULL) return 0;

    const char *p = saltar(fuente);
    while (*p) {
        char nom[16];
        int i = 0;
        while (es_ident(*p)) {
            if (i < 15) nom[i++] = *p;
            p++;
        }
        nom[i] = '\0';
        if (i == 0) return 0;
        p = saltar(p);

        if (strcmp(nom, "return") == 0) {
            return expresion(p, vars, nv, &p);
        }
        if (*p != '=') return 0;
        p = saltar(p + 1);

        long v = expresion(p, vars, nv, &p);
        if (nv >= 16) return 0;
        strncpy(vars[nv].nombre, nom, 15);
        vars[nv].nombre[15] = '\0';
        vars[nv].valor = v;
        nv++;

        p = saltar(p);
        if (*p == ';') p++;
    }
    return 0;
}
```

### Explicación del funcionamiento

**Lectura de sentencias**

El recorrido lee el identificador de la sentencia, lo compara contra `return` y, si no coincide, espera `=` y evalúa la expresión con `expresion()`. Esta función usa `leer()` para obtener un átomo (entero con signo o variable) y aplica como máximo un operador binario.

**Tabla de variables**

Cada asignación agrega una entrada nueva a la tabla de 16 posiciones y `valor_de()` busca el valor más reciente de un nombre. La función devuelve 0 como resultado cuando la fuente es nula, el programa no tiene `return` o la tabla se llena.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Seis programas representativos (la batería de 10 va en el proyecto) más diez comprobaciones complementarias fuera de la batería.

### Salida del harness

**Prueba de la implementación manual (`artesano_sesion40_c.c`):**

```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

**Prueba de la implementación IA (`ia_sesion40_c.c`):**

```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 0            FALLA
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 0            FALLA
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 0            FALLA
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 3/6 pruebas superadas
Aun hay 3 caso(s) sin resolver. Revisa tu implementacion.
```

**Resultado de la auditoría:**

La implementación manual (`artesano_sesion40_c.c`) superó las seis pruebas con `TODO EN VERDE`. La primera propuesta de IA (`ia_sesion40_c.c`) terminó en 3/6: los tres programas con más de una sentencia fallaron.

### Comprobaciones complementarias (fuera de la batería del harness)

**Implementación manual: 10/10.**

```text
=== COMPROBACIONES COMPLEMENTARIAS SESION 40 ===
x=1;x=x+2;return x (reasignacion)              esperado: 3        obtenido: 3        OK
programa vacio                                 esperado: 0        obtenido: 0        OK
fuente NULL                                    esperado: 0        obtenido: 0        OK
x=5 sin return                                 esperado: 0        obtenido: 0        OK
return -3 (signo)                              esperado: -3       obtenido: -3       OK
return_value = 9; return return_value          esperado: 9        obtenido: 9        OK
17 variables distintas + return 99             esperado: 0        obtenido: 0        OK
identificador de 17 caracteres                 esperado: 0        obtenido: 0        OK
solo espacios                                  esperado: 0        obtenido: 0        OK
x = 3; return x * 2                            esperado: 6        obtenido: 6        OK
```

**Implementación IA: 7/10**, con tres fallas:

```text
x=1;x=x+2;return x (reasignacion)              esperado: 3        obtenido: 1        FALLA
return_value = 9; return return_value          esperado: 9        obtenido: 0        FALLA
x = 3; return x * 2                            esperado: 6        obtenido: 0        FALLA
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La primera propuesta de IA omitió avanzar el puntero sobre los espacios en blanco después de `;`: la lectura del siguiente identificador empezaba en el espacio, encontraba un nombre vacío y terminaba el programa con 0. Por eso falló los tres programas con más de una sentencia del harness (3/6) y los casos `return_value = 9; ...` y `x = 3; return x * 2` de las complementarias.
>
> Lo solucioné en la implementación manual con `saltar(p + 1)` después de cada `;` y antes de leer cada identificador, además del salto inicial de la fuente.
>
> El segundo problema, que el harness no cubre, es la reasignación: la propuesta agrega una entrada nueva en cada asignación, así que `x=1;x=x+2;return x` deja dos entradas llamadas `x` y `buscar()` devuelve la primera (devolvió 1 en lugar de 3). El artesano busca el nombre antes de insertar y actualiza la entrada existente, respetando además la capacidad de 16 variables.
>
> Después de las correcciones, el harness terminó en 6/6 y las diez comprobaciones complementarias en 10/10.

---

**Firma digital:** bastorafael22-cloud
