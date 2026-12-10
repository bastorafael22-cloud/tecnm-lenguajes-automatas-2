# Bitácora de Requerimientos y Auditoría IA — Sesión 37

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness).

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Conexión de Frontend, TAC y Backend.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Durante la implementación manual identifiqué que el principal reto era generar correctamente el código ensamblador dentro de un buffer de memoria. Fue necesario organizar cada instrucción en una línea independiente y respetar la sintaxis que espera el ensamblador.
>
> También tuve que considerar la capacidad del buffer para evitar escribir más información de la que puede almacenar. Para solucionar esto utilicé `snprintf()`, que permite controlar el tamaño de la salida, y validé que los punteros no fueran nulos y que la capacidad fuera mayor que cero.
>
> Otro detalle importante fue utilizar `%%` dentro de la cadena de formato para que `snprintf()` escribiera correctamente el símbolo `%` en los registros del ensamblador, como `%rbp`, `%rsp` y `%rax`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Generar una función completa en ensamblador x86-64, incluyendo sección `.text`, símbolo global, etiqueta, prólogo, instrucción de retorno y epílogo. Validar los punteros y la capacidad del buffer. |
| **Output (O)** | Código modular en C que implemente `emitir_funcion()` respetando el contrato de `api_sesion37.h`, sin incluir `main()` y compilando sin advertencias. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy desarrollando un compilador en C para la materia Lenguajes
y Autómatas II. Necesito implementar una función que genere código
ensamblador x86-64 a partir del nombre de una función y un valor
entero de retorno.

ROL:
Actúa como un ingeniero de software especializado en compiladores,
lenguaje C y generación de código ensamblador.

ESPECIFICACIÓN:
Implementa la siguiente función respetando exactamente su firma:

int emitir_funcion(const char *nombre, int retorno,
                   char *salida, int cap);

La función debe generar un ensamblador que contenga:
.text
.globl nombre
nombre:
pushq %rbp
movq %rsp, %rbp
movq $retorno, %rax
leave
ret

Cada instrucción debe aparecer en su propia línea y terminar
con un salto de línea.

Si nombre o salida son NULL, o si cap es menor o igual a cero,
la función debe devolver -1 sin escribir en el buffer.

Si el espacio disponible no es suficiente, debe devolver -1
sin copiar una salida incompleta.

Si la generación se realiza correctamente, debe devolver 0.

Utiliza snprintf() para controlar el tamaño de la salida.
Respeta la firma original y no incluyas una función main().

OUTPUT:
Entrega únicamente el código C modular, compatible con
api_sesion37.h y compilable con:

gcc -std=c11 -Wall -Wextra -Werror
```

---

## 3. Código Devuelto por el Modelo

```c
/* ia_sesion37_c.c - Fase 2: El Cientifico
 *
 * Implementación robusta que cumple el contrato exacto de api_sesion37.h.
 */
#include "api_sesion37.h"
#include <stdio.h>
#include <string.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    char temporal[1024];
    int escrito = snprintf(temporal, sizeof(temporal),
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre, nombre, retorno
    );

    if (escrito < 0 || escrito >= cap) {
        return -1;
    }

    strcpy(salida, temporal);
    return 0;
}
```

### Explicación del funcionamiento

La función `emitir_funcion()` recibe el nombre de una función, el valor entero que debe devolver, un buffer de salida y la capacidad disponible.

Primero comprueba que los punteros sean válidos y que la capacidad sea mayor que cero. Después utiliza `snprintf()` para construir el código ensamblador en un buffer temporal.

El código generado contiene:

- `.text`: indica la sección de código.
- `.globl`: declara el símbolo como global.
- `nombre:`: establece la etiqueta de la función.
- `pushq %rbp` y `movq %rsp, %rbp`: forman el prólogo.
- `movq $retorno, %rax`: coloca el valor de retorno en el registro `%rax`.
- `leave` y `ret`: forman el epílogo y terminan la función.

Finalmente, verifica que la salida quepa en el buffer antes de copiarla. Si todo es correcto devuelve `0`; de lo contrario, devuelve `-1`.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Compilación de código fuente a ASM.

### Salida del harness

**Prueba de la implementación manual (`artesano_sesion37_c.c`):**

```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %%rbp                 esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %%rax              esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

**Prueba de la implementación IA (`ia_sesion37_c.c`):**

```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %%rbp                 esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %%rax              esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

**Resultado de la auditoría:**

Las dos implementaciones superaron las seis pruebas del harness. La compilación y ejecución terminaron correctamente, sin errores ni advertencias reportadas.

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Al revisar la implementación de IA detecté que el harness no comprueba qué sucede cuando el nombre de la función es demasiado largo para el buffer temporal de 1024 bytes. En ese caso, `snprintf()` puede truncar la generación y la función devuelve `-1`.
>
> También observé que no se comprueba directamente si el buffer de salida conserva su contenido original cuando ocurre un error por falta de espacio. Aunque la función evita copiar el contenido temporal cuando la capacidad es insuficiente, sería conveniente agregar una prueba específica para verificar este comportamiento.
>
> La implementación ya contempla las validaciones de punteros nulos, capacidad inválida y espacio insuficiente. Por eso no fue necesario modificarla para superar el harness. La mejora propuesta es ampliar las pruebas con nombres muy largos y comprobar que el buffer no se modifique cuando la función devuelve `-1`.

---

**Firma digital:** [Usuario de GitHub]
