A continuación, se explicará a nivel general el flujo de funcionamiento del programa. El script a ejecutar es program.py y de allí se irán concatenando llamadas a los otros scripts, duplicatescripts.py, most_frequent_blocks.py, statistics.py y finalmente, cluster.py

# program.py

Para la correcta ejecución del programa es necesario que el usuario pase por línea de comandos hasta un máximo de dos argumentos. El nombre del archivo a analizar siempre será un argumento obligatorio. El argumento opcional es -i que, en caso de indicarlo, ignorará los bloques descritos en el fichero **IgnoreBlocks.txt**. En caso de pasar más argumentos el programa mostrará un mensaje de error y creará un fichero de logs dónde escribirá los eventos que ocurran durante la ejecución. 

Sirve como script principal y como conductor del hilo de ejecución, cuyo objetivo principal es extraer el contenido del fichero JSON. En este script se declara la forma como se escribirán los registros de control de ejecuciones en el archivo de logs, útil para depurar y encontrar excepciones durante la ejecución.

# duplicateScripts.py

Este script toma como argumentos el nombre del fichero con su extensi´on correspondiente, el contenido del archivo JSON y el argumento opcional que indica si se ignoraran, o no, ciertos tipos de bloques.

El contenido del JSON se recorrería como un diccionario, empezando por la clave targets que contiene todos los objetos. Seguidamente se extrae la información relevante de la clave blocks, según el tipo de bloque que sea. En el código se irá almacenando en una variable de tipo diccionario, la clave/valor: block id:opcode, la cual será importante para encontrar y añadir en su posición correcta a los bloques de control y custom blocks.

Todos los tipos de bloques suelen tener una estructura similar pero no todos sus campos son relevantes. Las claves como **opcode**, **parent**, **next** y **topLevel** son esenciales para la organización y extracción de datos. Otras claves, como inputs y mutation no aparecen en todos los tipos de bloques, sin embargo, son igualmente imprescindibles para obtener el orden correcto del conjunto de scripts. Es importante enfatizar que el Block ID es un valor único por bloque, totalmente independiente del opcode. A continuación, se enumeran los casos genéricos y particulares considerados:

1. Si el valor de topLevel es True significa que el elemento es el primer bloque de mi script. En este caso el valor de la clave parent es null.

2. Si el valor de topLevel es False significa que el elemento no es el primer bloque. En este caso el valor de la clave parent contiene el Block ID del bloque superior.

3. La clave de opcode siempre tendr´a como valor un string con el nombre de ese bloque.

4. El valor de next puede ser un string con el Block ID del siquiente bloque o puede ser null. En este ´ultimo caso, puede ser porque es el ´ultimo elemento del script, porque es un bloque de control (control repeat, control forever) o porque es un bloque definido por el usuario (custom block).

5. Dentro del valor inputs se encuentra otra clave llamada substack que contiene los elementos internos de los bloques de control (control repeat, control forever, control if, control repeat until y control if else). Este valor es exclúsivo de este tipo de bloques.

6. Para el caso especial del bloque control if else el valor substack2 contiene una lista con la secuencia de bloques internas en el hilo condicional.

7. Se añaden las siguientes marcas de control al finalizar los siguientes bloques:
* Marca **“END IF”** al final de la primera condición de los bloques control if, control repeat until y control if else.
* Marca **“END ELSE”** al final de la segunda condición del bloque control if else.
* Marca **“END LOOP”** al final de todos los bloques de control.

Para los bloques personalizados por el usuario, los custom blocks, se tienen en cuenta los tres siguientes casos:

1. Para elementos con opcode cuyo valor sea procedures prototype:
* Su clave next tendrá siempre null como valor.
* Su clave parent tiene como valor el block ID de procedures definition.
* Su clave topLevel tendrá siempre false como valor. En su clave mutation se encuentra tanto el nombre de la función, como los argumentos y sus respectivos valores.

2. Para elementos con opcode cuyo valor sea procedures definition:
* Su clave parent tendrá siempre null como valor.
* Su clave topLevel tendrá siempre true como valor.
* En su clave inputs se encuentra la sucesión de bloques que conforman mi custom block.

3. Para elementos con opcode cuyo valor sea procedures call:
* En su clave mutation se encuentra el nombre de la función lo que permitirá contabilizar el número de llamadas.

Uno de los principales problemas al momento de analizar el JSON ha sido ordenar de forma correcta la estructura de bloques, ya que por defecto no se muestran de forma ordenada. Para lograrlo se crean dos diccionarios: scripts dict que almacena como valor los bloques de cada sprite y el diccionario blocks dict que almacena como clave el block id de cada bloque y como valor su opcode. Adem´as, este ´ultimo es esencial para insertar bloques seg´un el block id del parent que le corresponda.

Una vez se tiene todos los bloques de cada sprite ordenados se procede a obtener los bloques duplicados. Esto se logra gracias a la funci´on find dups, que toma como argumento una lista de bloques. Puede ser, exclusiva para los bloques de cada objeto (_intra-sprite_)o para todos los
bloques del proyecto (_project-wide_). La función hace uso de la clase sequenceMatcher para comparar, palabra a palabra, cada bloque entre sí y devolver una lista con los bloque que más se repitan en cada iteración.

Para finalizar se ejecuta la función finalize que genera tres ficheros de tipo JSON.

* “filename”-sprite.json: Contendr´a las cadena de bloques mas repetidos por objeto.
* “filename”-project.json: Contendr´a las cadena de bloques mas repetidos en todo el programa.
* “filename”-custom.json: Contendrá informaci´on relevante sobre los bloques personalizadoss presente en cada script, adem´as del recuento de llamadas.

# most_frequent_blocks.py

Este script toma como argumento un fichero JSON e itera sobre sus elementos para buscar y contabilizar los opcodes de los bloques que m´as se repiten. Luego, ordena los bloques por frecuencia de uso y los guarda en un nuevo archivo JSON: blocks.json donde le asigna un caracter a cada bloque según su frecuencia de repetición. Al bloque mas repetido le corresponde la primera letra del abecedario y así sucesivamente completando la cadena de caracteres definida en la variable _characters_.

# statistics.py

Este script analiza los ficheros JSON generados por el código de duplicateScripts.py con ayuda de los módulos counter, defaultdict y json. Luego, la función **json2dna ** carga el contenido del fichero blocks.json en el diccionario _blocks dict_ y, a continuación, define la variable _characters_ que contiene todos los caracteres posibles. La función itera sobre cada elemento de la lista de duplicados y si el elemento no está en el diccionario del blocks.json, se le asigna un nuevo caracter a dicho bloque. Luego, se añade al diccionario de scripts, cada secuencia de bloques con los caracteres correspondientes asignados en blocks dict. Luego se a˜nade el elemento al final de la lista block list. Finalmente, la lista block list se convierte en una cadena y se a˜nade a la lista scripts.

# cluster.py

El algoritmo que se emplea es el algoritmo de propagaci´on por afinidad es un algoritmo de aprendizaje autom´atico que se utiliza para encontrar patrones ocultos en datos no estructurados. Se basa en la idea de que los datos que se parecen a unos pocos puntos de datos son más probable que sean similares a otros puntos de datos. El algoritmo se ejecuta en iteraciones, en cada iteración, se seleccionan algunos puntos de datos y se les asignan etiquetas. Luego, el algoritmo busca otros puntos de datos que se parezcan a los puntos de datos etiquetados y les asigna las mismas etiquetas. El algoritmo continúa iterando hasta que todos los puntos de datos hayan sido etiquetados. El código de este script importa la función de levenshtein de la biblioteca distance y la función Counter de la biblioteca collections. Luego, define una función llamada **json2dna **  que toma como argumento un archivo JSON y devuelve los scripts como caracteres. En la función main, el código convierte los scripts en una matriz y luego usa la función de levenshtein para calcular la similitud entre los scripts. Finalmente, el código imprime los resultados del clustering.