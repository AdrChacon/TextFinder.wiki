## Tree  
`Tree` es un árbol binario de búsqueda que contiene las palabras de los textos que son añadidos a la biblioteca, así como su lista de ocurrencias.
### Atributos:  
* `root`: Corresponde a la raíz del árbol, es una variable de clase Node utilizada para acceder a la raíz del árbol  
* `instance`: Es una variable estática de clase Tree, mediante esta variable se permite implementar el patrón de diseño Singleton, de esta forma, no es posible instanciar a la clase Tree más de una vez  

### Métodos:  
* `add`: Agrega un nuevo nodo al árbol conteniendo la palabra nueva ó actualiza el nodo en caso de que la palabra ya exista en el árbol
* `addOcurrence`: El archivo donde se encontró y la posición de la palabra en el documento al nodo que contiene la palabra  
* ``getOcurrences`: Obtiene la lista de ocurrencias de una palabra  
* `clear`: Elimina el contenido del árbol al eliminar la referencia hacia el nodo que se encuentra actualmente en la raíz  
* `getInstance`: Obtiene la única instancia del árbol  

## Node  
`Node` corresponde a los nodos del árbol binario de búsqueda `Tree`  

### Atributos
* `left`: Corresponde al nodo hijo izquierdo
* `right`: Corresponde al nodo hijo derecho
* `wordOcurrences`: Es la lista de ocurrencias de la palabra en los documentos
* `word`: La palabra

### Métodos:  
* `getLeft` & `setLeft`: Permite acceder y establecer, respectivamente, al nodo hijo izquierdo  
* `getRight` & `setRight`: Permite acceder y establecer, respectivamente, al nodo hijo derecho  
* `getWordOcurrences`: Retorna la lista de ocurrencias de la palabra
* `getWord`: Retorna la palabra almacenada en el nodo  
