# Bitácora de Requerimientos y Auditoría IA — Sesión 38

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness).

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Llamada a ensamblador `as` y enlazador `gcc`.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Durante la implementación manual identifiqué que el principal reto era procesar correctamente la tabla de símbolos para contar únicamente aquellos que terminan con `:U`, ya que representan símbolos que todavía no están definidos.
>
> Para resolverlo utilicé `strdup()` y `strtok()`. La primera función permite crear una copia de la cadena original para no modificarla, mientras que la segunda permite separar los símbolos y analizarlos individualmente.
>
> También fue necesario utilizar `strlen()` para conocer la longitud de cada token y `strcmp()` para comprobar si sus últimos dos caracteres corresponden a `:U`.
>
> En la función `codigo_salida()` utilicé una operación AND con `0xFF` para conservar únicamente los ocho bits inferiores del valor de retorno.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Calcular el código de salida de un programa conservando los ocho bits inferiores y contar los símbolos indefinidos de una tabla que utiliza las marcas `:U` y `:T`. |
| **Output (O)** | Código modular en C que implemente `codigo_salida()` y `simbolos_sin_resolver()`, respetando las firmas del contrato y compilando sin advertencias. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy desarrollando un compilador en C para la materia Lenguajes
y Autómatas II. Necesito implementar dos funciones relacionadas
con el enlace de archivos objeto y la creación de ejecutables ELF.

ROL:
Actúa como un ingeniero de software especializado en C,
sistemas operativos, compiladores y enlazadores.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando exactamente
sus firmas:

int codigo_salida(int retorno_main);
int simbolos_sin_resolver(const char *tabla);

La función codigo_salida debe conservar únicamente los ocho
bits inferiores del valor recibido utilizando:

retorno_main & 0xFF

La función simbolos_sin_resolver debe recibir una cadena con
símbolos separados por espacios. Cada símbolo termina en :U
si está indefinido o en :T si está definido.

Debe contar únicamente los tokens que terminan en :U.

Considera los siguientes casos:
- Una tabla NULL debe devolver 0.
- Una tabla vacía debe devolver 0.
- Los símbolos terminados en :T no deben contarse.
- Los símbolos terminados en :U deben contarse.
- La función no debe modificar la cadena original.
- Debe liberar la memoria dinámica utilizada.

OUTPUT:
Entrega código C modular, sin función main(), compatible con
api_sesion38.h y compilable con:

gcc -std=c11 -Wall -Wextra -Werror

Respeta las firmas originales y evita bibliotecas no estándar.
```

---

## 3. Código Devuelto por el Modelo

```c
/* ia_sesion38_c.c - Fase 2: El Cientifico
 *
 * Pega aqui el codigo que te devolvio la IA, con la MISMA firma
 * que declara api_sesion38.h. No puede traer main().
 */
#define _DEFAULT_SOURCE
#include "api_sesion38.h"
#include <string.h>
#include <stdlib.h>

int codigo_salida(int retorno_main) {
    return (retorno_main & 0xFF);
}

int simbolos_sin_resolver(const char *tabla) {
    if (tabla == NULL || *tabla == '\0') {
        return 0;
    }

    // Reservar copia en memoria para la tokenización con strtok
    char *duplicado = strdup(tabla);
    if (!duplicado) {
        return 0;
    }

    int indefinidos = 0;
    char *token = strtok(duplicado, " \t\n\r");
    while (token != NULL) {
        size_t len = strlen(token);
        if (len >= 2 && strcmp(token + len - 2, ":U") == 0) {
            indefinidos++;
        }
        token = strtok(NULL, " \t\n\r");
    }

    free(duplicado);
    return indefinidos;
}
```

### Explicación del funcionamiento

**Función `codigo_salida()`**

Esta función recibe el valor que devuelve `main()` y utiliza la operación `& 0xFF` para conservar únicamente los ocho bits inferiores.

Por ejemplo:

- `codigo_salida(42)` devuelve `42`.
- `codigo_salida(256)` devuelve `0`.
- `codigo_salida(-1)` devuelve `255` en el entorno utilizado para las pruebas.

**Función `simbolos_sin_resolver()`**

Esta función recibe una cadena con los nombres de los símbolos y sus marcas de estado.

- `:U` representa un símbolo indefinido.
- `:T` representa un símbolo definido.

Primero comprueba si la cadena es nula o está vacía. Después crea una copia con `strdup()` y utiliza `strtok()` para separar los tokens. Mediante `strlen()` y `strcmp()` comprueba cuáles terminan en `:U`.

Finalmente, libera la memoria con `free()` y devuelve el total de símbolos indefinidos.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Comprobación de código de salida (`$?`) y conteo de símbolos sin resolver.

### Salida del harness

**Prueba de la implementación IA (`ia_sesion38_c.c`):**

```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

**Resultado de la auditoría:**

La implementación manual (`artesano_sesion38_c.c`) y la implementación de IA (`ia_sesion38_c.c`) superaron las seis pruebas del harness. Ambas ejecuciones terminaron correctamente con un resultado de 6/6 pruebas superadas.

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Al revisar el código de IA identifiqué que no se contempla de manera específica el caso en que `strdup()` falle al reservar memoria. Actualmente, cuando ocurre esa situación, la función devuelve `0`, el mismo resultado que se utiliza cuando no existen símbolos indefinidos.
>
> Esto podría provocar que un error de asignación de memoria se confunda con una tabla que no contiene símbolos pendientes de resolver.
>
> La implementación ya libera correctamente la memoria cuando termina el procesamiento y contempla cadenas nulas y vacías. Para mejorarla, sería conveniente definir una forma de distinguir un error de memoria de un resultado válido y agregar pruebas adicionales para diferentes espacios en blanco, saltos de línea y fallos de asignación.
>
> No fue necesario modificar el código para superar el harness, ya que las seis pruebas proporcionadas se ejecutaron correctamente. La mejora propuesta consiste en fortalecer el manejo de errores y ampliar los casos de prueba.

---

**Firma digital:** [Usuario de GitHub]
