En esta sección se presentará a continuación una breve descripción de los algoritmos que se consideran fundamentales para la ejecución de la aplicación.

## Carga de archivos 
Con lo que respecta a esta sección del proyecto se implementaron varios algoritmos según el formato de cada archivo y si se considera una carpeta por cargar. A continuación se presentará una breve descripción de cada uno.

### Cargar Documentos Docx
La carga de archivos .docx consiste en varios pasos, cabe resaltar que para la edición y el manejo de archivos de este formato fue necesario el uso de la librería Apache POI. Para comenzar el proceso de carga o indización se procede a tomar la ruta original del archivo deseado. posterior se carga el documento haciendo uso de la librería externa, esto para que pueda ser leído correctamente.

Una vez el archivo esté cargado se crea una copia de este en formato .txt, la cual será agregada a la biblioteca de la aplicación. Por medio de la clase XWPFWordExtractor de la librería se extrae el contenido del documento .docx y se envia a un método encargado de transcribirlo al documento en formato txt.

Por otra parte con el mismo texto tomado del archivo original, se envía a un método que se encarga de tomar ese texto y descomponerlo en palabras y cada una de ellas es agregada a una lista temporal. Con la lista de palabras esta es enviada al método encargado de calcular el árbol que va a contener todas las palabras del documento. Para el cálculo del árbol se toma en cuenta que si en la lista de palabra se encuentra una que ya está en uno de los nodos del árbol, se procede a agregarla a una lista de  ocurrencias que posee dicho nodo. 