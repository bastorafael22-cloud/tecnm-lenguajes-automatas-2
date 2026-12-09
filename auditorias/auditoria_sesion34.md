# Bitácora de Requerimientos y Auditoría IA — Sesión 34

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila (Stack Frame) y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Configuración de punteros RBP y RSP.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Durante la implementación manual identifiqué que la principal dificultad era calcular correctamente el tamaño del marco de pila para que el puntero RSP mantuviera una alineación de 16 bytes. También tuve que considerar los registros callee-saved que se preservan antes de reservar espacio para las variables locales.
>
> Para resolverlo utilicé una condición que verifica si el tamaño calculado cumple con la alineación requerida. En caso de que no se cumpla, incremento el espacio reservado hasta encontrar el valor adecuado.
>
> También agregué una validación para rechazar valores negativos, devolviendo -1, y para el epílogo utilicé la instrucción compacta `leave; ret`.

### Implementación manual

```c
#include "api_sesion34.h"

int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    int n = locales;

    while ((16 + 8 * callee_saved + n) % 16 != 0) {
        n++;
    }

    return n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
|---|---|
| **Contexto (C)** | Lenguaje C99, compilador GCC y cumplimiento de las reglas de compilación con `-Wall -Wextra -Werror`. |
| **Rol (R)** | Ingeniero de software especializado en sistemas, arquitectura de computadoras y compiladores. |
| **Especificación (E)** | Implementar el cálculo del marco de pila respetando la alineación de 16 bytes, considerando variables locales y registros callee-saved. Rechazar valores negativos con -1. |
| **Output (O)** | Código C modular que implemente `marco_alineado()` y `epilogo()`, respetando las firmas originales y sin incluir una función `main()`. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy trabajando en el laboratorio de Lenguajes y Autómatas II,
Sesión 34, sobre Marco de Pila (Stack Frame) y Prólogo/Epílogo.
El proyecto utiliza lenguaje C99 y GCC.

ROL:
Actúa como un ingeniero de software especializado en
arquitectura de computadoras y desarrollo de compiladores.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando exactamente
las firmas declaradas en api_sesion34.h:

int marco_alineado(int locales, int callee_saved);
const char *epilogo(void);

La función marco_alineado debe:
1. Recibir los bytes de variables locales.
2. Considerar los registros callee-saved preservados.
3. Calcular el menor tamaño N que cubra las variables locales.
4. Garantizar que el tamaño del marco cumpla con la
   alineación de 16 bytes.
5. Devolver -1 si locales o callee_saved son negativos.

La función epilogo debe devolver exactamente:
"leave; ret"

RESTRICCIONES:
- Utilizar C99.
- No modificar las firmas.
- No incluir main().
- No utilizar bibliotecas no estándar.
- Evitar advertencias con -Wall -Wextra -Werror.
- Mantener el código sencillo y modular.

OUTPUT:
Entrega el código completo de ambas funciones,
con comentarios explicativos y listo para compilar
junto con el harness_sesion34_c.c.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion34.h"

int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    // Calcular el residuo requerido para la alineación
    int residuo_esperado = (8 * callee_saved) % 16;

    if (residuo_esperado != 0) {
        residuo_esperado = 16 - residuo_esperado;
    }

    // Ajustar el espacio de variables locales
    int n = locales;
    int residuo_actual = n % 16;

    if (residuo_actual < residuo_esperado) {
        n += (residuo_esperado - residuo_actual);
    } else if (residuo_actual > residuo_esperado) {
        n += (16 - residuo_actual + residuo_esperado);
    }

    return n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

### Explicación del código

**Función marco_alineado():**

Se encarga de calcular el espacio que necesita una función en la pila. Primero verifica que los valores recibidos no sean negativos. Después calcula el residuo necesario para conseguir la alineación de 16 bytes, tomando en cuenta los registros callee-saved.

Finalmente ajusta el tamaño de las variables locales para devolver el menor espacio que cumple con la condición solicitada.

**Función epilogo():**

Devuelve la secuencia `leave; ret`, que representa la salida de la función.

- `leave`: restaura el marco de pila anterior utilizando RBP y RSP.
- `ret`: regresa al punto desde donde fue llamada la función.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Preservación de registros Callee-Saved.

### Salida del harness

**Comando utilizado:**

```bash
gcc -std=c11 -Wall -Wextra -Werror harness_sesion34_c.c ia_sesion34_c.c -o test_ia && ./test_ia
```

**Resultado obtenido:**

```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> Al revisar la implementación de la IA identifiqué que no contempla explícitamente el desbordamiento de enteros cuando recibe valores positivos demasiado grandes. Por ejemplo, al realizar la operación `8 * callee_saved`, el resultado podría superar el límite permitido por el tipo de dato int.
>
> Detecté esta situación al analizar las operaciones aritméticas y compararlas con las restricciones del contrato. Aunque la implementación cumple con los seis casos solicitados por el harness, sería conveniente agregar validaciones para evitar desbordamientos con valores extremos.
>
> También observé que el harness únicamente comprueba un valor negativo en el parámetro locales, por lo que sería conveniente agregar otra prueba con callee_saved negativo.
>
> Como resultado, comprobé que la IA proporciona una solución funcional para los casos evaluados, pero es necesario revisar sus limitaciones y no depender únicamente de que las pruebas aparezcan en verde.

---

**Firma digital:** [Usuario de GitHub]
