# Bitácora de Requerimientos y Auditoría IA — Sesión 40

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Compilador Modular Funcional Completo.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

Durante la implementación manual de la función `ejecutar_programa()` identifiqué que uno de los principales retos era mantener el orden correcto de las asignaciones y administrar las variables sin utilizar memoria dinámica.

Para resolverlo utilicé un arreglo de estructuras `Variable` con una capacidad máxima de 16 elementos, donde cada variable almacena su nombre y su valor.

También tuve que controlar el recorrido del código fuente mediante punteros, identificar la palabra reservada `return`, reconocer el operador de asignación y separar correctamente las expresiones.

Una dificultad importante fue validar los caracteres antes de leer los nombres de las variables, evitando que el programa se quedara procesando una entrada incorrecta.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
|---|---|
| **Contexto (C)** | Implementación de un intérprete de un mini lenguaje en C99 utilizando GCC. |
| **Rol (R)** | Ingeniero de software especializado en compiladores y lenguajes de programación. |
| **Especificación (E)** | Implementar `ejecutar_programa()` para interpretar asignaciones, almacenar variables y evaluar expresiones con los operadores +, - y *. |
| **Output (O)** | Código C funcional, modular, compatible con el contrato `api_sesion40.h` y con las pruebas del harness. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy desarrollando un compilador modular en C99 para la materia
Lenguajes y Autómatas II. Necesito implementar una función que
interprete un mini lenguaje de asignaciones y return.

ROL:
Actúa como un ingeniero de software especializado en compiladores,
lenguajes de programación y desarrollo en C.

ESPECIFICACIÓN:
Implementa la función:

long ejecutar_programa(const char *fuente);

Requisitos:
1. Si fuente es NULL, devolver cero.
2. Recorrer las instrucciones respetando su orden.
3. Reconocer asignaciones mediante el operador =.
4. Almacenar hasta 16 variables.
5. Permitir los operadores +, - y *.
6. Las variables no asignadas deben valer cero.
7. Las variables deben conservar sus valores.
8. Al encontrar return, evaluar y devolver el resultado.
9. Si no existe return, devolver cero.
10. Utilizar las funciones auxiliares proporcionadas.
11. No modificar api_sesion40.h.
12. No incluir main().
13. Compilar con -Wall -Wextra -Werror.

OUTPUT:
Entrega el código completo en C99, sin bibliotecas no estándar,
respetando la firma establecida y explicando su funcionamiento.
```

---

## 3. Código Devuelto por el Modelo

**Archivo:** `ia_sesion40_c.c`

El siguiente código contiene las funciones auxiliares y la implementación de `ejecutar_programa()`.

```c
#include "api_sesion40.h"
#include <string.h>
#include <ctype.h>

const char *saltar(const char *p) {
    while (*p == ' ' || *p == '\t' ||
           *p == '\n' || *p == '\r')
        p++;
    return p;
}

int es_letra(char c) {
    return isalpha((unsigned char)c) || c == '_';
}

int es_alnum(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

const char *leer_nombre(const char *p,
                        char *destino, int cap) {
    int len = 0;

    while (es_alnum(*p)) {
        if (len < cap - 1)
            destino[len++] = *p;
        p++;
    }

    destino[len] = '\0';
    return p;
}

long buscar(const Variable *vars, int n,
            const char *nombre) {
    for (int i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0)
            return vars[i].valor;
    }

    return 0;
}

const char *leer_atomo(const char *p,
                       const Variable *vars,
                       int n, long *valor) {
    p = saltar(p);
    int signo = 1;

    if (*p == '+' || *p == '-') {
        if (*p == '-')
            signo = -1;

        p++;
        p = saltar(p);
    }

    if (*p >= '0' && *p <= '9') {
        long v = 0;

        while (*p >= '0' && *p <= '9') {
            v = v * 10 + (*p - '0');
            p++;
        }

        *valor = signo * v;
        return p;
    }

    if (es_letra(*p)) {
        char nombre[16];
        p = leer_nombre(p, nombre, 16);
        *valor = signo * buscar(vars, n, nombre);
        return p;
    }

    *valor = 0;
    return p;
}

long evaluar(const char *p, const Variable *vars,
             int n, const char **fin) {
    long a = 0;
    long b = 0;

    p = leer_atomo(p, vars, n, &a);
    p = saltar(p);

    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p;
        p++;

        p = leer_atomo(p, vars, n, &b);

        if (op == '+')
            a += b;
        else if (op == '-')
            a -= b;
        else
            a *= b;
    }

    *fin = p;
    return a;
}

long ejecutar_programa(const char *fuente) {
    if (!fuente)
        return 0;

    Variable tabla[16];
    int vars_count = 0;
    const char *p = fuente;

    while (1) {
        p = saltar(p);

        if (*p == '\0')
            break;

        char id[16];
        p = leer_nombre(p, id, 16);
        p = saltar(p);

        if (strcmp(id, "return") == 0) {
            const char *fin;
            return evaluar(p, tabla, vars_count, &fin);
        }

        if (*p == '=') {
            p++;

            const char *fin;
            long val = evaluar(p, tabla, vars_count, &fin);
            p = fin;

            int pos = -1;

            for (int i = 0; i < vars_count; i++) {
                if (strcmp(tabla[i].nombre, id) == 0) {
                    pos = i;
                    break;
                }
            }

            if (pos != -1) {
                tabla[pos].valor = val;
            } else if (vars_count < 16) {
                strncpy(tabla[vars_count].nombre, id, 15);
                tabla[vars_count].nombre[15] = '\0';
                tabla[vars_count].valor = val;
                vars_count++;
            }
        }

        p = saltar(p);

        if (*p == ';')
            p++;
    }

    return 0;
}
```

### Explicación del código

El programa funciona mediante un recorrido secuencial del texto fuente. Primero identifica los nombres de las variables y después comprueba si se trata de una asignación o de una instrucción `return`.

Cuando encuentra una asignación, evalúa su expresión y almacena el resultado en el arreglo de variables. Cuando encuentra `return`, obtiene el valor correspondiente y termina la ejecución.

Las variables que todavía no han sido declaradas devuelven cero mediante la función `buscar()`.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Seis programas representativos.

### Salida del harness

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

### Verificación de los criterios de aceptación

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

Al revisar el código generado por la IA encontré que no validaba si el primer carácter de cada instrucción era una letra válida antes de llamar a `leer_nombre()`.

Esto puede provocar que el puntero no avance cuando encuentra un carácter inválido, generando un ciclo infinito.

Mi implementación manual sí contempla esta situación mediante la condición:

```c
if (!es_letra(*p)) {
    break;
}
```

De esta manera se comprueba el carácter antes de intentar leer el nombre de una variable.

El problema fue identificado mediante la comparación de las dos implementaciones y la revisión del recorrido del código. Los seis casos del harness no detectan esta situación, por lo que fue necesario realizar una revisión adicional.

Esto demuestra que no basta con obtener seis pruebas aprobadas: también es necesario analizar el código y considerar entradas diferentes a las proporcionadas por el evaluador.

### Análisis de complejidad

- **Complejidad temporal:** O(n), considerando que el número de variables está limitado a 16 y que las búsquedas tienen un costo máximo constante.
- **Complejidad espacial:** O(1), debido a que se utiliza un arreglo estático de 16 variables y no se utiliza memoria dinámica.

---


**Firma digital:** [Usuario de GitHub]
