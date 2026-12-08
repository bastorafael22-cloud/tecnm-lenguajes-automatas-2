# Bitácora de Requerimientos y Auditoría IA — Sesión 33

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Rafael Antonio Castillo Basto  
**Matrícula:** 24531348  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Manejo de pila ante agotamiento de registros.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al implementar las funciones identifiqué que era necesario calcular correctamente cuántos valores vivos exceden la cantidad de registros disponibles. También tuve que considerar el caso en que los valores caben en los registros, para no reservar ranuras innecesarias. En la selección de la víctima, el principal cuidado fue recorrer el arreglo de próximos usos y elegir el valor cuyo próximo uso estuviera más lejano. Además, debía resolver los empates seleccionando el índice menor y comprobar que un arreglo NULL o vacío devolviera -1.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Calcular las ranuras de derrame necesarias y seleccionar la víctima con el próximo uso más lejano. Si hay empate, elegir el índice menor. Si el arreglo es NULL o está vacío, devolver -1. |
| **Output (O)** | Código modular en C, sin `main()`, respetando las firmas del encabezado y con análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 33 de Lenguajes y Autómatas II.
El tema es Derramamiento a Memoria (Register Spilling).
Necesito implementar dos funciones en C para administrar los
valores temporales cuando la cantidad de valores vivos supera
los registros disponibles.

Rol:
Actúa como un ingeniero de software especializado en sistemas,
arquitectura de computadoras y compiladores.

Especificación:
Implementa las siguientes funciones respetando exactamente
sus firmas:

int ranuras_derrame(int vivas, int registros);
int victima_desalojo(const int *proximos, int n);

La función ranuras_derrame debe devolver la cantidad de valores
que exceden los registros disponibles. Si los valores vivos
caben en los registros, debe devolver 0.

La función victima_desalojo debe seleccionar el índice del valor
cuyo próximo uso sea el más lejano. Si varios valores tienen
el mismo próximo uso, debe elegir el índice menor.

Si el arreglo proximos es NULL o n es menor o igual a cero,
debe devolver -1.

Output:
Entrega únicamente código modular en C, sin función main(),
compatible con GCC y las opciones -Wall -Wextra -Werror.
Incluye un análisis breve de la complejidad temporal y espacial.
No utilices bibliotecas no estándar.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion33.h"
#include <stddef.h>

int ranuras_derrame(int vivas, int registros) {
    return (vivas > registros) ? (vivas - registros) : 0;
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) {
        return -1;
    }

    int indice_max = 0;
    int val_max = proximos[0];

    for (int i = 1; i < n; i++) {
        if (proximos[i] > val_max) {
            val_max = proximos[i];
            indice_max = i;
        }
    }

    return indice_max;
}
```

**Análisis de complejidad:**

- `ranuras_derrame()`: complejidad temporal O(1), porque realiza una comparación y una resta como máximo.
- `victima_desalojo()`: complejidad temporal O(n), porque recorre el arreglo para encontrar el próximo uso más lejano.
- Complejidad espacial de ambas funciones: O(1), porque utilizan únicamente variables auxiliares y no reservan memoria dinámica.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Casos de cálculo de ranuras, selección de víctima, empate y arreglo NULL.

### Salida del harness

```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

**Lista de aceptación:**

- [x] Caso base y límites evaluados por el harness superados sin Crash.
- [x] No se observaron accesos fuera de límites ni asignaciones dinámicas en el código probado.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La implementación de la IA resolvió correctamente los seis casos del harness. Sin embargo, identifiqué que no se probaron algunos casos adicionales, como valores negativos en `vivas` o `registros`, ni arreglos con valores negativos en sus próximos usos. El contrato del laboratorio no especifica cómo deben tratarse esos valores, por lo que sería necesario definir ese comportamiento antes de modificar la implementación.
>
> También comprobé que el empate se resuelve correctamente porque el ciclo solamente actualiza el índice cuando encuentra un valor estrictamente mayor (`>`), conservando así el primer índice cuando los próximos usos son iguales. No fue necesario corregir el código para superar las pruebas proporcionadas.

---

**Firma digital:** [Usuario de GitHub]
