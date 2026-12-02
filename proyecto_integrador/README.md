# Proyecto Integrador · Lenguajito

Compilador en C11 para el lenguaje definido en [gramatica.md](docs/gramatica.md).
El binario de salida se genera en la raíz del repositorio como `lenguajito`.

## Qué funciona

- **Hito 1:** lexer con posiciones y `--tokens`; parser descendente y `--ast`;
  errores léxicos/sintácticos `S01` y diagnósticos semánticos `E01`.
- **Hito 2:** bloques, `if/else`, `while`, `print`; tabla de símbolos con
  ámbitos, shadowing, inicialización, errores `E01`, `E02`, `E04` y recuperación
  de errores de sintaxis; `--run` ejecuta el programa generado.
- **Hito 3:** TAC para las construcciones del lenguaje, plegado de constantes y
  eliminación iterativa de temporales muertos.
- También está implementado `--asm` para Linux x86-64 como base del Hito 4.

## Qué falta / límites conocidos

- El backend y `--run` requieren Linux x86-64 con `as` y `gcc`; en Windows
  nativo `--run` informa que requiere WSL o Linux.
- No hay nombres de integrantes ni reparto individual documentados todavía;
  el equipo debe completar esos datos antes de entregar.
- Las demos siguen pendientes de presentación por el equipo.

Tags de entrega publicados: [`v0.1-hito1`](https://github.com/bastorafael22-cloud/tecnm-lenguajes-automatas-2/tree/v0.1-hito1),
[`v0.2-hito2`](https://github.com/bastorafael22-cloud/tecnm-lenguajes-automatas-2/tree/v0.2-hito2) y
[`v0.3-hito3`](https://github.com/bastorafael22-cloud/tecnm-lenguajes-automatas-2/tree/v0.3-hito3). Los tres apuntan a esta versión
integrada; consulta las bitácoras vinculadas abajo para revisar cada alcance.

## Construir y probar

Desde esta carpeta:

```bash
make
make test-hito1
make test-hito2
make test-hito3
make test
../lenguajito tests/hito1/01_expresion.lj --ast
```

La definición de hitos está en [PROYECTO.md](../PROYECTO.md); el estado detallado
de las entregas está en [docs/avances.md](docs/avances.md) y las bitácoras C-R-E-O
en `docs/entrega_hitoN.md`.
