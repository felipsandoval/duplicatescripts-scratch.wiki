> [[English|Usage-Guide]] · **Español**

# Uso

## Requisitos previos

- **Python 3.8+** (verificado en CI con Python 3.11, 3.12 y 3.13)
- `pip`

## Instalación

```bash
git clone https://github.com/felipsandoval/duplicatescripts-scratch.git
cd duplicatescripts-scratch

# Analizador principal (sin dependencias externas)
pip install .

# Con soporte opcional de clustering (numpy + scikit-learn)
pip install ".[clustering]"

# Instalación editable para desarrollo (incluye pytest y build)
pip install -e ".[clustering,dev]"
```

## Ejecución del CLI

Una vez instalado, puedes ejecutar `scratch-dups` desde **cualquier carpeta**:

```bash
scratch-dups <fichero(.sb3 | .json | .zip)> [opciones]
```

O directamente sin instalar:

```bash
PYTHONPATH=src python3 -m scratch_dups <fichero(.sb3 | .json | .zip)> [opciones]
```

## Opciones disponibles

| Flag | Descripción |
|---|---|
| `-i`, `--ignore` | Ignora los opcodes incluidos en `IgnoreBlocks.txt` (incluyendo `END_LOOP`, `END_IF`, `END_ELSE`). |
| `--ignore-file PATH` | Permite indicar un fichero personalizado de bloques ignorados. |
| `--min-blocks N` | Longitud mínima de bloques coincidentes para considerar duplicado (por defecto: `6`). |
| `--format {text,json,csv,html}` | Formato de salida (por defecto: `text`). |
| `-o`, `--output PATH` | Guarda el informe en un archivo en lugar de imprimirlo en pantalla. |
| `--no-cluster` | Omite la fase de clustering por propagación por afinidad. |
| `--log-file PATH` | Escribe logs de depuración en un archivo. |
| `--version` | Muestra la versión instalada y sale. |

## Ejemplos

```bash
# Analizar un proyecto Scratch 3.0
scratch-dups data/test.sb3

# Ignorar bloques triviales y exportar en JSON
scratch-dups data/test.sb3 -i --format json -o report.json

# Analizar en lote un ZIP y exportar resumen en CSV
scratch-dups data/test_projects.zip -i --format csv -o summary.csv

# Generar un informe HTML autocontenido con umbral personalizado
scratch-dups data/test.sb3 -i --min-blocks 8 --format html -o report.html
```

## Ejecución de tests unitarios

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -p "test_*.py" -v
```

---

## Licencia

Distribuido bajo la [Licencia MIT](https://github.com/felipsandoval/duplicatescripts-scratch/blob/master/LICENSE).