# Bitácora de Requerimientos y Auditoría IA — Sesión 35

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Parámetros por Registro y Convención ABI  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8 y R9.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Durante la implementación manual identifiqué que la principal dificultad era asignar correctamente los argumentos de una función a los registros correspondientes, respetando la convención ABI System V. Tuve que diferenciar los registros utilizados para argumentos enteros y los utilizados para argumentos flotantes.
>
> Para resolverlo utilicé dos arreglos independientes: uno para los registros enteros y otro para los registros flotantes. De esta manera, cada tipo de argumento utiliza su propio contador y no interfiere con la asignación del otro.
>
> También agregué condiciones para verificar que el índice se encuentre dentro del rango permitido. Cuando se excede la cantidad de registros disponibles, la función devuelve la palabra `pila`.
>
> Finalmente, implementé la función `en_pila()` para calcular cuántos argumentos deben enviarse a la pila cuando se supera la capacidad de los registros disponibles.

### Implementación manual

```c
#include "api_sesion35.h"
#include <stdio.h>
#include <string.h>

const char *registro_argumento(int indice, char tipo) {
    if (tipo == 'e') {
        static const char *regs_enteros[] = {
            "%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9"
        };

        if (indice >= 0 && indice < 6) {
            return regs_enteros[indice];
        }

    } else if (tipo == 'f') {
        static const char *regs_flotantes[] = {
            "%xmm0", "%xmm1", "%xmm2", "%xmm3",
            "%xmm4", "%xmm5", "%xmm6", "%xmm7"
        };

        if (indice >= 0 && indice < 8) {
            return regs_flotantes[indice];
        }
    }

    return "pila";
}

int en_pila(int total, int flotantes) {
    int enteros = total - flotantes;

    int enteros_en_pila =
        (enteros > 6) ? (enteros - 6) : 0;

    int flotantes_en_pila =
        (flotantes > 8) ? (flotantes - 8) : 0;

    return enteros_en_pila + flotantes_en_pila;
}
```

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | Lenguaje C99, compilador GCC y bibliotecas estándar sin dependencias externas. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, arquitectura de computadoras y compiladores. |
| **Especificación (E)** | Aplicar la convención ABI System V para asignar argumentos enteros a seis registros generales y argumentos flotantes a ocho registros XMM. Calcular los argumentos que exceden la capacidad de ambos grupos. |
| **Output (O)** | Código C modular que implemente `registro_argumento()` y `en_pila()`, respetando las firmas originales y sin incluir `main()`. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy trabajando en el laboratorio de Lenguajes y Autómatas II,
Sesión 35, sobre el paso de parámetros por registro y la
convención ABI System V AMD64.

ROL:
Actúa como un ingeniero de software especializado en
arquitectura de computadoras y desarrollo de compiladores.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando exactamente
las firmas declaradas en api_sesion35.h:

const char *registro_argumento(int indice, char tipo);
int en_pila(int total, int flotantes);

La función registro_argumento debe:
1. Asignar argumentos enteros y punteros a los registros:
   %rdi, %rsi, %rdx, %rcx, %r8 y %r9.
2. Asignar argumentos flotantes a los registros:
   %xmm0 hasta %xmm7.
3. Utilizar índices independientes para enteros y flotantes.
4. Devolver "pila" cuando el índice exceda los registros.
5. Devolver "pila" cuando el tipo no sea reconocido.

La función en_pila debe:
1. Recibir el total de argumentos y la cantidad de flotantes.
2. Calcular cuántos argumentos enteros exceden los seis
   registros disponibles.
3. Calcular cuántos argumentos flotantes exceden los ocho
   registros XMM disponibles.
4. Sumar ambos resultados y devolver la cantidad total
   de argumentos que terminan en la pila.

RESTRICCIONES:
- Utilizar lenguaje C99.
- No modificar las firmas originales.
- No incluir main().
- Utilizar bibliotecas estándar.
- Evitar advertencias con -Wall -Wextra -Werror.
- Mantener el código sencillo, modular y eficiente.

OUTPUT:
Entrega el código completo de ambas funciones,
con comentarios explicativos y listo para compilar
junto con harness_sesion35_c.c.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion35.h"
#include <stddef.h>

const char *registro_argumento(int indice, char tipo) {
    if (tipo == 'e') {
        switch (indice) {
            case 0: return "%rdi";
            case 1: return "%rsi";
            case 2: return "%rdx";
            case 3: return "%rcx";
            case 4: return "%r8";
            case 5: return "%r9";
            default: return "pila";
        }

    } else if (tipo == 'f') {
        switch (indice) {
            case 0: return "%xmm0";
            case 1: return "%xmm1";
            case 2: return "%xmm2";
            case 3: return "%xmm3";
            case 4: return "%xmm4";
            case 5: return "%xmm5";
            case 6: return "%xmm6";
            case 7: return "%xmm7";
            default: return "pila";
        }
    }

    return "pila";
}

int en_pila(int total, int flotantes) {
    int enteros = total - flotantes;

    int enteros_pila =
        (enteros > 6) ? (enteros - 6) : 0;

    int flotantes_pila =
        (flotantes > 8) ? (flotantes - 8) : 0;

    return enteros_pila + flotantes_pila;
}
```

### Explicación del código

**Función registro_argumento():**

Se encarga de identificar qué registro le corresponde a cada argumento dependiendo de su tipo.

- Los argumentos enteros utilizan los registros `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8` y `%r9`.
- Los argumentos flotantes utilizan los registros `%xmm0` hasta `%xmm7`.
- Si el índice está fuera del rango permitido, devuelve `pila`.
- Si recibe un tipo no reconocido, también devuelve `pila`.

**Función en_pila():**

Calcula cuántos argumentos deben enviarse a la pila.

Primero obtiene la cantidad de argumentos enteros restando los flotantes al total. Después verifica cuántos enteros exceden los seis registros disponibles y cuántos flotantes exceden los ocho registros XMM.

Finalmente suma ambas cantidades para obtener el total de argumentos que terminan en la pila.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Funciones con múltiples parámetros.

### Salida del harness

**Comando utilizado para compilar y ejecutar la implementación de IA:**

```bash
gcc -std=c11 -Wall -Wextra -Werror harness_sesion35_c.c ia_sesion35_c.c -o test_ia && ./test_ia
```

**Resultado obtenido:**

```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> Al revisar el código generado por la IA identifiqué que no valida explícitamente los valores negativos de los parámetros de la función `en_pila()`. Por ejemplo, si se recibe una cantidad de flotantes mayor que el total de argumentos o un total negativo, el cálculo puede producir resultados incorrectos.
>
> También observé que el harness no comprueba directamente los índices negativos en `registro_argumento()` ni los tipos de argumentos diferentes de 'e' y 'f'.
>
> Detecté estas situaciones revisando las condiciones del código y comparándolas con el contrato de la actividad. La implementación devuelve correctamente los resultados de los seis casos solicitados, pero sería conveniente agregar validaciones para los valores inválidos y pruebas adicionales para comprobar esos escenarios.
>
> Esto demuestra que no basta con obtener un resultado de 6/6 pruebas superadas, sino que también es importante analizar el código y comprobar su comportamiento ante situaciones que no aparecen en el harness.

---

**Firma digital:** [Usuario de GitHub]
