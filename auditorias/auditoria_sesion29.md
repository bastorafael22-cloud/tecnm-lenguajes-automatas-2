# Bitácora de Requerimientos y Auditoría IA — Sesión 29

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Detección de código inalcanzable.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al desarrollar la función identifiqué que el principal problema era detectar las instrucciones que ya no podían ejecutarse después de un GOTO o RETURN. También tuve que considerar que las etiquetas siempre deben conservarse porque representan puntos de entrada alcanzables. Una dificultad fue compactar las instrucciones dentro del mismo arreglo sin modificar el orden original de las que permanecen. Para resolverlo utilicé dos índices: uno para recorrer las instrucciones y otro para guardar las instrucciones que deben conservarse. También fue necesario controlar el estado de código muerto para volver a permitir instrucciones cuando se encuentra una etiqueta.

### Código manual — artesano_sesion29_c.c

```c
#include "api_sesion29.h"
#include <stdio.h>
#include <string.h>

int eliminar_muerto(char lineas[][64], int n) {
    if (n <= 0) return 0;

    int j = 0;
    int muerto = 0;

    for (int i = 0; i < n; i++) {
        int len = strlen(lineas[i]);

        // Una etiqueta termina con ':' y siempre es alcanzable
        if (len > 0 && lineas[i][len - 1] == ':') {
            muerto = 0;
        }

        if (!muerto) {
            if (i != j) {
                strcpy(lineas[j], lineas[i]);
            }

            // Detectar GOTO o RETURN
            if (strstr(lineas[j], "GOTO") != NULL ||
                strstr(lineas[j], "RETURN") != NULL) {
                muerto = 1;
            }

            j++;
        }
    }

    return j;
}
```

### Salida del harness — Fase 1: El Artesano

```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Analizar el flujo de instrucciones después de retornos y GOTO para identificar y eliminar bloques de código inalcanzables, conservando las etiquetas. |
| **Output (O)** | Código modular en C y análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 29 de Lenguajes y Autómatas II.
Necesito implementar una función de eliminación de código muerto
(Dead Code Elimination) para instrucciones TAC utilizando C99.

Rol:
Actúa como un ingeniero de software especializado en compiladores
y optimización de código intermedio.

Especificación:
Implementa la siguiente función respetando exactamente
la firma del archivo api_sesion29.h:

int eliminar_muerto(char lineas[][64], int n);

Requisitos:
1. Recorrer las instrucciones TAC del arreglo.
2. Detectar las instrucciones GOTO y RETURN.
3. Eliminar las instrucciones posteriores a GOTO o RETURN
   hasta encontrar una etiqueta.
4. Reconocer las etiquetas porque terminan en dos puntos (:).
5. Conservar siempre las etiquetas.
6. Después de encontrar una etiqueta, continuar conservando
   las instrucciones alcanzables.
7. Compactar las instrucciones en el mismo arreglo.
8. Mantener el orden original de las instrucciones conservadas.
9. Devolver la cantidad final de instrucciones.
10. Si la lista está vacía, devolver 0.
11. No utilizar memoria dinámica.
12. No incluir main(), porque el harness proporciona su propio main().
13. Compilar con:
    gcc -std=c11 -Wall -Wextra -Werror

Output:
Entrega código modular en C y análisis de complejidad
temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

**Archivo:** ia_sesion29_c.c

```c
#include "api_sesion29.h"
#include <string.h>

int eliminar_muerto(char lineas[][64], int n) {
    if (n <= 0) return 0;

    int j = 0;
    int muerto = 0;

    for (int i = 0; i < n; i++) {
        int len = strlen(lineas[i]);

        if (len > 0 && lineas[i][len - 1] == ':') {
            muerto = 0;
        }

        if (!muerto) {
            if (i != j) {
                strcpy(lineas[j], lineas[i]);
            }

            if (strstr(lineas[j], "GOTO") != NULL ||
                strstr(lineas[j], "RETURN") != NULL) {
                muerto = 1;
            }

            j++;
        }
    }

    return j;
}
```

**Análisis de complejidad:**

- **Complejidad temporal:** O(n), porque recorre una sola vez la lista de instrucciones. Cada instrucción tiene una longitud máxima de 64 caracteres.
- **Complejidad espacial auxiliar:** O(1), porque utiliza variables locales y no reserva memoria dinámica.
- **Memoria de salida:** O(1) adicional, ya que compacta las instrucciones directamente en el arreglo original.
- **Optimización:** elimina las instrucciones inalcanzables después de GOTO o RETURN y conserva las etiquetas y el orden original.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Eliminación de bloques inalcanzables después de GOTO y RETURN, conservación de etiquetas, código sin instrucciones muertas y lista vacía.

### 4.1 Salida del harness — Fase 1: El Artesano

**Comando de compilación:**

```bash
gcc -std=c11 -Wall -Wextra -Werror \
harness_sesion29_c.c artesano_sesion29_c.c -o test_artesano

./test_artesano
```

**Salida obtenida:**

```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

### 4.2 Salida del harness — Fase 2: El Científico (Código IA)

**Comando de compilación:**

```bash
gcc -std=c11 -Wall -Wextra -Werror \
harness_sesion29_c.c ia_sesion29_c.c -o test_ia

./test_ia
```

**Salida obtenida:**

```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

### Lista de verificación

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> Al revisar el código generado por la IA identifiqué que utilizaba strstr para buscar las palabras GOTO y RETURN. Esto puede ocasionar errores porque busca esas palabras en cualquier parte de la instrucción y no necesariamente como una instrucción de control.
>
> Por ejemplo, podría detectar incorrectamente una variable o expresión que contenga el texto RETURN o GOTO, aunque no represente una instrucción de salto o retorno.
>
> Para mejorar este comportamiento se debe comprobar que GOTO o RETURN aparezcan como operadores de control al inicio de la instrucción, permitiendo espacios al principio y verificando que después de la palabra exista un espacio, una tabulación o el final de la cadena.
>
> También sería conveniente validar que el arreglo lineas no sea NULL antes de recorrerlo. El harness proporcionado comprobó seis situaciones y todas fueron superadas tanto por la implementación manual como por la implementación de IA. Sin embargo, no incluyó pruebas de coincidencias parciales de GOTO y RETURN ni de apuntadores NULL, por lo que estos casos requieren pruebas adicionales.

---

**Firma digital:** [Usuario de GitHub]
