# Bitácora de Requerimientos y Auditoría IA — Sesión 39

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Inspección de tiempos y fugas de memoria.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Durante la implementación manual tuve que considerar cómo calcular correctamente los bloques de memoria necesarios para almacenar los objetos. Utilicé `long long` para evitar que la multiplicación del número de objetos por su tamaño se realizara directamente con un entero de capacidad limitada.
>
> Para la función `fugas_en_log()`, tuve que crear una copia dinámica de la cadena utilizando `malloc()`, recorrer sus tokens con `strtok()` y liberar la memoria con `free()`. También agregué validaciones para detectar liberaciones sin reservas anteriores y tokens que no fueran válidos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Implementar un medidor de bloques de arena y un contador de reservas sin liberar. Detectar liberaciones de más y tokens inválidos, administrar correctamente la memoria dinámica y respetar el contrato de las funciones. |
| **Output (O)** | Código modular en C, sin `main()`, compatible con `api_sesion39.h` y compilación con `-Wall -Wextra -Werror`. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy desarrollando un compilador en C para la materia Lenguajes y Autómatas II.
Necesito implementar dos funciones relacionadas con la auditoría de memoria.

Rol:
Actúa como un ingeniero de software especializado en C y compiladores.

Especificación:
Implementa las funciones respetando exactamente estas firmas:

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

La función bloques_arena debe calcular cuántos bloques de arena se necesitan
para almacenar los objetos. Cada bloque se llena antes de solicitar otro y
se reserva el bloque completo aunque quede espacio sobrante.

La función fugas_en_log debe procesar una cadena con tokens separados
por espacios:
- "m" representa una reserva.
- "f" representa una liberación.
- Cualquier otro token es inválido.
- Si hay más liberaciones que reservas, debe devolver -1.
- Si aparece un token inválido, debe devolver -1.
- Si la bitácora es válida, debe devolver las reservas que siguen vivas.

Utiliza memoria dinámica de manera segura, libera toda la memoria reservada
y evita advertencias al compilar con -Wall -Wextra -Werror.

Output:
Entrega código C modular, sin main(), respetando las firmas originales
y preparado para compilar con el harness de la sesión 39.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion39.h"
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0 || tamano <= 0 || bloque <= 0) {
        return 0;
    }
    long long bytes_totales = (long long)objetos * tamano;
    long long bloques = bytes_totales / bloque;
    if (bytes_totales % bloque != 0) {
        bloques++;
    }
    return (int)bloques;
}

int fugas_en_log(const char *log) {
    if (log == NULL) {
        return -1;
    }

    // Implementación manual de strdup compatible con C11 estricto
    size_t len = strlen(log);
    char *duplicado = malloc(len + 1);
    if (duplicado == NULL) {
        return -1;
    }
    strcpy(duplicado, log);

    int reservas = 0;
    char *token = strtok(duplicado, " ");

    while (token != NULL) {
        if (strlen(token) > 0) {
            if (strcmp(token, "m") == 0) {
                reservas++;
            } else if (strcmp(token, "f") == 0) {
                reservas--;
                if (reservas < 0) {
                    free(duplicado);
                    return -1;
                }
            } else {
                free(duplicado);
                return -1;
            }
        }
        token = strtok(NULL, " ");
    }

    free(duplicado);
    return reservas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Compilación y ejecución de las implementaciones manual y de IA.

### Salida del harness

```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] bloques_arena(3, 6, 10)            esperado: 3            obtenido: 3            OK
[ 5] bloques_arena(1, 11, 10)           esperado: -1           obtenido: -1           OK
[ 6] fugas_en_log(espacios mixtos)      esperado: 0            obtenido: 0            OK
[ 7] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 8] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 9] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 9/9 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```


La misma salida de 9/9 se obtuvo compilando y ejecutando `ia_sesion39_c.c`.

* [x] Harness ampliado compilado con gcc C11 y -Wall -Wextra -Werror; 9/9 casos pasan en cada implementacion.
* [x] Revision estatica: fugas_en_log libera la copia en retornos normales y de error; bloques_arena no reserva memoria.
* [x] Complejidad revisada: bloques_arena es O(1); fugas_en_log es O(n) en tiempo y espacio.

### Reporte Critico

El caso 3 objetos de 6 bytes en bloques de 10 bytes revelo que la formula anterior redondeaba el total de bytes y devolvia 2, aunque cada bloque solo admite un objeto completo. Corregi ambas implementaciones para calcular objetos_por_bloque = bloque / tamano y redondear hacia arriba el numero de objetos entre esa capacidad. Si un objeto no cabe, se devuelve -1.

Agregue al harness el contraejemplo, el objeto demasiado grande y una bitacora separada con tabulador y salto de linea. Ambas implementaciones dieron 9/9, compiladas con gcc C11, -Wall -Wextra -Werror. La revision de memoria fue estatica; no se ejecuto un detector de fugas.
---

**Firma digital:** [Usuario de GitHub]
