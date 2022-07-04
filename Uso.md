# Preparación del entorno

`pip install -r requirements.txt`

Módulos necesarios especificados en [requirements.txt](https://github.com/felipsandoval/duplicatescripts-scratch/blob/master/DuplicateScripts/requirements.txt). También se ignoran las marcas de control: **END_LOOP**, **END_IF** y **END_ELSE_IF**.

# Ejecución del programa

`python3 program.py <fichero(.SB3 o .JSON o .ZIP)> [-i]`

-i (OPCIONAL): Ignora bloques especificados en [IgnoreBlocks.txt](https://github.com/felipsandoval/duplicatescripts-scratch/blob/master/DuplicateScripts/IgnoreBlocks.txt)

# Ejecución de test unitarios:

`python -m unittest discover`
