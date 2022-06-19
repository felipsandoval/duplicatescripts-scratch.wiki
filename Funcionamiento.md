A continuación, se explicará a nivel general el flujo de funcionamiento del programa. El script a ejecutar es program.py y de allí se irán concatenando llamadas a los otros scripts, duplicatescripts.py, most_frequent_blocks.py, statistics.py y finalmente, cluster.py

# program.py

Para la correcta ejecución del programa es necesario que el usuario pase por línea de comandos hasta un máximo de dos argumentos. El nombre del archivo a analizar siempre será un argumento obligatorio. El argumento opcional es -i que, en caso de indicarlo, ignorará los bloques descritos en el fichero **IgnoreBlocks.txt**. En caso de pasar más argumentos el programa mostrará un mensaje de error y creará un fichero de logs dónde escribirá los eventos que ocurran durante la ejecución. 

Sirve como script principal y como conductor del hilo de ejecución, cuyo objetivo principal es extraer el contenido del fichero JSON. En este script se declara la forma como se escribirán los registros de control de ejecuciones en el archivo de logs, útil para depurar y encontrar excepciones durante la ejecución.

# duplicateScripts.py

# most_frequent_blocks.py

# statistics.py

# cluster.py

