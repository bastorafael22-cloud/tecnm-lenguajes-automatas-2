# Bitácora de Requerimientos y Auditoría IA — Sesión 36

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness).

---

## 1. Fase 1: El Artesano (Dificultad Manual)

* **Reto:** Instrucciones `cmp`, `jmp` y saltos condicionales.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Durante la elaboración manual tuve que identificar qué instrucción de salto corresponde a cada operador relacional. La principal dificultad fue distinguir entre las comparaciones con signo y sin signo, porque utilizan instrucciones diferentes en ensamblador. Por ejemplo, para el operador menor que (`<`), cuando existe signo se utiliza `jl`, mientras que sin signo se utiliza `jb`.
>
> También fue necesario utilizar la función `strcmp()` para comparar las cadenas de operadores y comprobar que los valores recibidos fueran válidos. Otro detalle importante fue verificar que, cuando se recibe un operador desconocido o un puntero nulo, las funciones respondan de manera segura.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Traducir operadores relacionales a instrucciones de salto condicional, distinguiendo comparaciones con signo y sin signo. Evaluar las comparaciones entre dos valores y responder de forma segura ante operadores desconocidos. |
| **Output (O)** | Código modular en C que implemente `salto_para()` y `evaluar_salto()`, respetando las firmas del contrato y compilando sin advertencias con `-Wall -Wextra -Werror`. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy desarrollando un compilador en C para la materia Lenguajes y
Autómatas II. Necesito implementar la traducción de comparaciones
relacionales a instrucciones de salto condicional de ensamblador
AT&T.

ROL:
Actúa como un ingeniero de software especializado en compiladores,
lenguaje C y arquitectura de computadoras.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando exactamente sus firmas:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

La función salto_para debe traducir los operadores:
<, <=, >, >=, == y !=.

Para comparaciones con signo utiliza:
<  -> jl
<= -> jle
>  -> jg
>= -> jge

Para comparaciones sin signo utiliza:
<  -> jb
<= -> jbe
>  -> ja
>= -> jae

Para igualdad y diferencia utiliza:
== -> je
!= -> jne

Si el operador es desconocido o el puntero es NULL,
salto_para debe devolver "nop".

La función evaluar_salto debe comparar los valores recibidos
y devolver 1 cuando la condición sea verdadera y 0 cuando sea falsa.
Si recibe un operador desconocido o NULL, debe devolver 0.

OUTPUT:
Entrega únicamente el código C modular, sin función main(),
incluyendo api_sesion36.h. Debe compilar con:
gcc -std=c11 -Wall -Wextra -Werror

Evita bibliotecas no estándar y conserva las firmas originales.
```

---

## 3. Código Devuelto por el Modelo

```c
/* ia_sesion36_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion36.h. No puede traer main().
 */
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (!operador) return "nop";

    if (strcmp(operador, "==") == 0) return "je";
    if (strcmp(operador, "!=") == 0) return "jne";

    if (con_signo) {
        if (strcmp(operador, "<") == 0) return "jl";
        if (strcmp(operador, "<=") == 0) return "jle";
        if (strcmp(operador, ">") == 0) return "jg";
        if (strcmp(operador, ">=") == 0) return "jge";
    } else {
        if (strcmp(operador, "<") == 0) return "jb";
        if (strcmp(operador, "<=") == 0) return "jbe";
        if (strcmp(operador, ">") == 0) return "ja";
        if (strcmp(operador, ">=") == 0) return "jae";
    }

    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (!operador) return 0;

    if (strcmp(operador, "==") == 0) return (a == b);
    if (strcmp(operador, "!=") == 0) return (a != b);
    if (strcmp(operador, "<") == 0) return (a < b);
    if (strcmp(operador, "<=") == 0) return (a <= b);
    if (strcmp(operador, ">") == 0) return (a > b);
    if (strcmp(operador, ">=") == 0) return (a >= b);

    return 0;
}
```

### Explicación del funcionamiento

**Función `salto_para()`**

Esta función recibe un operador relacional y una bandera que indica si la comparación utiliza signo. Dependiendo de estos datos, devuelve la instrucción de salto correspondiente.

- `jl`, `jle`, `jg` y `jge`: comparaciones con signo.
- `jb`, `jbe`, `ja` y `jae`: comparaciones sin signo.
- `je`: salto cuando los valores son iguales.
- `jne`: salto cuando los valores son diferentes.
- `nop`: respuesta cuando el operador no es válido o el puntero es nulo.

**Función `evaluar_salto()`**

Realiza directamente la comparación entre los valores `a` y `b`. Utiliza operadores relacionales de C y devuelve 1 si la condición se cumple o 0 si no se cumple.

Ambas funciones permiten representar las condiciones que posteriormente pueden utilizarse para construir estructuras de control como `if` y `while` dentro de un compilador.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

* **Pruebas ejecutadas:** Traducción de operadores relacionales y evaluación de comparaciones para estructuras `if` y ciclos en ensamblador.

### Salida del harness

**Prueba de la implementación IA (`ia_sesion36_c.c`):**

```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

**Resultado de la auditoría:**

La implementación de IA superó las seis pruebas del harness. También se ejecutó la implementación manual (`artesano_sesion36_c.c`), que obtuvo igualmente un resultado de 6/6 pruebas superadas. Ambas compilaciones finalizaron correctamente utilizando las opciones `-std=c11 -Wall -Wextra -Werror`.

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La IA omitió probar algunos casos adicionales, especialmente cuando se recibe un operador desconocido, un puntero nulo o cuando se evalúan comparaciones con valores negativos y extremos de tipo `long`.
>
> Al revisar el código detecté que ambas funciones contemplan el caso de un puntero nulo y también tienen una respuesta predeterminada para operadores desconocidos. Sin embargo, el harness solamente comprueba seis situaciones y no verifica directamente esos casos adicionales.
>
> Para comprobar el comportamiento, revisé las condiciones de cada función y confirmé que `salto_para()` devuelve `"nop"` cuando el operador no está reconocido, mientras que `evaluar_salto()` devuelve `0`. También identifiqué que sería conveniente ampliar el harness con pruebas para `<=`, `>`, `!=`, operadores inválidos, punteros nulos y valores negativos.
>
> No fue necesario modificar el código de IA para superar las pruebas proporcionadas, ya que obtuvo 6/6 resultados correctos. La mejora propuesta consiste en ampliar las pruebas para comprobar más situaciones y tener una auditoría más completa.

---

**Firma digital:** [Usuario de GitHub]
