> [[English|Architecture-&-How-It-Works]] · **Español**

# Funcionamiento

Esta página describe el flujo interno de análisis de **`scratch-dups` v2.0.0**, organizado bajo la estructura estándar de paquete Python `src/scratch_dups/`.

```text
.sb3 / .json / .zip
        │
        ▼
    cli.py  ──(extracción en memoria y orquestación)──┐
        │                                             │
        ▼                                             ▼
   analyzer.py                                   encoder.py
(parseo estructural, SequenceMatcher,        (mapa frecuencia de
 métricas de custom blocks)                   opcode → carácter)
        │                                             │
        └──────────────────────┬──────────────────────┘
                               ▼
                           stats.py
                (codificación ADN y top-N patrones)
                               │
                               ▼
                          cluster.py
             (distancia Levenshtein en Python puro +
              AffinityPropagation opcional)
```

---

## 1. `cli.py` (CLI y orquestación)

Punto de entrada accesible tanto mediante el comando `scratch-dups` (definido en `pyproject.toml`) como con `python -m scratch_dups`.

- Gestiona argumentos con `argparse` (`--ignore`, `--ignore-file`, `--min-blocks`, `--format`, `--output`, `--no-cluster`, `--log-file`, `--version`).
- Lee archivos `.sb3`, `.json` y lotes `.zip` **directamente en memoria** con `zipfile`, sin crear ficheros temporales ni cambiar el directorio de trabajo.
- Coordina `analyzer`, `encoder`, `stats` y `cluster`, y exporta el informe estructurado en **texto**, **JSON**, **CSV** o **HTML** autocontenido.
- Solo genera un fichero de logs cuando se indica `--log-file`.

---

## 2. `analyzer.py` (Parseo de bloques y detección de duplicados)

Recorre el JSON de proyectos **Scratch 3.0** empezando por `targets` (escenario y sprites) y sus diccionarios `blocks`.

### Campos clave en Scratch 3.0

Como los bloques aparecen desordenados en el JSON e indexados por **Block ID**, se usan los siguientes campos para reconstruir el orden de ejecución:

| Campo | Función |
|---|---|
| `opcode` | Cadena que identifica el tipo de bloque (ej. `motion_movesteps`). |
| `topLevel` | `True` si es el primer bloque del script (`parent` es `null`); `False` en caso contrario. |
| `parent` | Block ID del bloque padre o anterior. |
| `next` | Block ID del siguiente bloque, o `null` si es el final de la pila. |
| `inputs.SUBSTACK` | Secuencia interna en bucles y condicionales (`control_repeat`, `control_forever`, `control_if`, `control_repeat_until`, `control_if_else`). |
| `inputs.SUBSTACK2` | Segunda rama condicional dentro de `control_if_else`. |
| `mutation` | Firma de la función (`proccode`) y argumentos de los bloques personalizados. |

### Marcas de control

Para conservar la estructura de anidamiento al aplanar los scripts se insertan marcas explícitas:
- `END_IF` — al final de la primera rama de `control_if`, `control_repeat_until` y `control_if_else`.
- `END_ELSE` — al final de la rama `else` de `control_if_else`.
- `END_LOOP` — al final de todo bloque de control.

### Bloques personalizados (*My Blocks*)

- **`procedures_prototype`**: `topLevel = False`, `next = null`, `parent` apunta a `procedures_definition`; almacena `proccode` y argumentos en `mutation`.
- **`procedures_definition`**: `topLevel = True`, `parent = null`; referencia el cuerpo del bloque mediante `inputs`.
- **`procedures_call`**: se contabiliza por `mutation.proccode` para medir el grado de reutilización y abstracción.

### Detección de duplicados (`find_dups`)

Utiliza `difflib.SequenceMatcher.find_longest_match()` para encontrar subsecuencias repetidas con longitud ≥ `--min-blocks` (por defecto `6`) **sin mutar la lista original**:
- **Intra-sprite**: todas las subsecuencias duplicadas dentro de cada sprite individual.
- **Project-wide**: subsecuencias duplicadas considerando todos los sprites del proyecto.

El método `DuplicateScripts.to_dict()` devuelve un diccionario estructurado reutilizable desde interfaces web o APIs.

---

## 3. `encoder.py` (Codificación por frecuencia)

Cuenta la frecuencia de cada opcode en el proyecto y asigna a cada uno un carácter único ordenado de mayor a menor frecuencia, usando un alfabeto limpio sin espacios (con respaldo en el área privada de Unicode si hiciera falta). El mapa se mantiene en memoria sin escribir `blocks.json` como efecto secundario.

---

## 4. `stats.py` (Codificación ADN y estadísticas)

Convierte las secuencias duplicadas en cadenas compactas de caracteres (`json2dna`) y calcula con `collections.Counter` los **top-N patrones duplicados más frecuentes** (por defecto `10`), traduciéndolos de nuevo a opcodes legibles.

*(Renombrado desde `statistics.py` para evitar ocultar el módulo estándar de Python.)*

---

## 5. `cluster.py` (Agrupación no supervisada)

Agrupa patrones duplicados similares mediante **Affinity Propagation** (`scikit-learn`) sobre una matriz precalculada de **distancia de Levenshtein** negativa.

- **Levenshtein en Python puro**: elimina la dependencia heredada `Distance==0.1.3`.
- **Dependencias opcionales**: `numpy` y `scikit-learn` se importan bajo demanda; si no están instaladas, el clustering se omite con un aviso claro sin interrumpir el análisis.
- **Reproducible**: fija `random_state=42`.

---

## Licencia

Distribuido bajo la [Licencia MIT](https://github.com/felipsandoval/duplicatescripts-scratch/blob/master/LICENSE).