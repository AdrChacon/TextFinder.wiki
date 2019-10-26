1. Como usuario quiero una aplicación que me permita buscar palabras o frases en textos para facilitar la búsqueda de información
2. Como usuario quiero poder agregar archivos de texto a la aplicación para poder utilizarlos en la búsqueda
3. Como usuario quiero ver dónde aparece lo que busco en los textos para obtener citas fácilmente
4. Como usuario quiero ver los archivos que agrego en una lista para poder acceder a ellos con facilidad
5. Como usuario quiero poder ordenar lo archivos según su nombre, tamaño del archivo y fecha de creación
6. Como usuario quiero poder eliminar y actualizar los archivos que he subido para mantener los archivos al día
7. Como usuario quiero abrir los archivos directamente de la aplicación para utilizarlos fácilmente
8. Como usuario quiero que las búsquedas me muestren todas las instancias en las que aparece lo que busco en todos los documentos  

Descomposición de historias de usuario en tareas  
1. Buscar palabras  
* Permitir al usuario buscar palabras o frases en los textos que se han agregado
2. Agregar archivos  
* Permitir al usuario agregar cualquier cantidad de archivos
* Crear estructura de datos que almacene las palabras de cada texto agregado
* Cargar archivos docx  
* Cargar archivos pdf  
* Cargar archivos txt
3. Ubicación en texto  
* Permitir al usuario ver el contexto de la palabra o frase que se está buscando
4. Lista de archivos  
* Mostrar los archivos actualmente agregador en el programa
5. Ordenar archivos
* Permitir al usuario ordenar los archivos actualmente agregados según sus propiedades
* Tamaño: RadixSort
* Fecha de creación: BubbleSort
* Nombre del archivo: QuickSort
6. Eliminar/Actualizar
* Agregar funcionalidad que permita remover un archivo de la aplicación
* Agregar funcionalidad que verifique los archivos de texto y los actualice en caso de que haya algún cambio
7. Abrir archivos
* Permitir al usuario abrir los archivos directamente desde la aplicación
8. Instancias de palabra
* Crear método que permita verificar en qué archivos de texto aparece la palabra o frase que se busca
