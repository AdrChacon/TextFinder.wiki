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

### Atributos:
* `left`: Corresponde al nodo hijo izquierdo
* `right`: Corresponde al nodo hijo derecho
* `wordOcurrences`: Es la lista de ocurrencias de la palabra en los documentos
* `word`: La palabra

### Métodos:  
* `getLeft` & `setLeft`: Permite acceder y establecer, respectivamente, al nodo hijo izquierdo  
* `getRight` & `setRight`: Permite acceder y establecer, respectivamente, al nodo hijo derecho  
* `getWordOcurrences`: Retorna la lista de ocurrencias de la palabra
* `getWord`: Retorna la palabra almacenada en el nodo  

## Mi_Lista  
`Mi_Lista` es una lista doblemente enlazada que almacena a los documentos.  

### Atributos:
* `first`: Corresponde al primer nodo en la lista
* `last`: Corresponde al último nodo en la lista
* `length`: Es el largo de la lista  

### Métodos:  
* `clearList`: Limpia el contenido de la lista al eliminar las referencias al nodo inicial y final de la lista
* `isEmpty`: Verifica si la lista está vacía
* `get`: Retorna el nodo en el índice especificado
* `deleteAt`: Elimina el nodo en el índice especificado
* `addLast`: Agrega un nodo al final de la lista
* `reverseList`: Invierte la lista
* `getLength`: Retorna la longitud de la lista 

## Documents  
`Documents` corresponde a los nodos de la lista enlazada `Mi_Lista`  

### Atributos:  
* `text`: El texto del documento
* `name`: Nombre del documento
* `date`: Fecha de creación
* `size`: Tamaño en disco del documento
* `realSize`: Tamaño en disco del documento
* `prev`: Referencia al nodo anterior
* `next`: Referencia al nodo siguiente

### Métodos:
* `toInt`: Regresa el tamaño del archivo como un numero entero
* `getText & setText`: Permite acceder y establecer el texto
* `getName & setName`: Permite acceder y establecer el nombre
* `getDate & setDate`: Permite acceder y establecer la fecha
* `getSize & setSize`: Permite acceder y establecer el tamaño 
