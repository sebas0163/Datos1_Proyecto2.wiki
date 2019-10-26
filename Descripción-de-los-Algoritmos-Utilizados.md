En esta sección se presentará a continuación una breve descripción de los algoritmos que se consideran fundamentales para la ejecución de la aplicación.

## Carga de archivos 
Con lo que respecta a esta sección del proyecto se implementaron varios algoritmos según el formato de cada archivo y si se considera una carpeta por cargar. A continuación se presentará una breve descripción de cada uno.

### Cargar Documentos Docx
La carga de archivos .docx consiste en varios pasos, cabe resaltar que para la edición y el manejo de archivos de este formato fue necesario el uso de la librería Apache POI. Para comenzar el proceso de carga o indización se procede a tomar la ruta original del archivo deseado. posterior se carga el documento haciendo uso de la librería externa, esto para que pueda ser leído correctamente.

Una vez el archivo esté cargado se crea una copia de este en formato .txt, la cual será agregada a la biblioteca de la aplicación. Por medio de la clase XWPFWordExtractor de la librería se extrae el contenido del documento .docx y se envia a un método encargado de transcribirlo al documento en formato txt.

Por otra parte con el mismo texto tomado del archivo original, se envía a un método que se encarga de tomar ese texto y descomponerlo en palabras y cada una de ellas es agregada a una lista temporal. Con la lista de palabras esta es enviada al método encargado de calcular el árbol que va a contener todas las palabras del documento. Para el cálculo del árbol se toma en cuenta que si en la lista de palabra se encuentra una que ya está en uno de los nodos del árbol, se procede a agregarla a una lista de  ocurrencias que posee dicho nodo. 


Finalmente, posterior del cálculo del árbol, se crea una instancia de la clase documento la que tendrá en ella todos los datos necesarios del árbol(nombre, tamaño, fecha, árbol,ruta...) y esta es guardada en una lista de documento que contiene la biblioteca.

### Cargar Documentos Pdf
Este algoritmo es muy similar al anterior, pero con la diferencia que al ser un archivo en formato pdf el que está siendo cargado, es necesario el uso de otra librería externa para poder manejarlo de la mejor manera. En este caso se optó por el uso de la librería Apache pdfbox.

Se inicia la carga de la misma forma que con los docx, solo que aquí se toma el texto usando la clase PDFTextStripper. De la misma manera el archivo se toma y se crea una copia en la cual se traslada el texto original.

El texto es separado en palabras y cada una es añadida al árbol. Finalmente todos estos datos son agregados a la instancia de la clase documento y guardado en la biblioteca.

### Carga de Documentos Txt
Con lo que respecta a la carga de archivos txt, no es necesario el uso de librerías externas, esto por que Java posee una encargada de leer estos archivos. Para este archivo solo es necesario tomarlo y copiarlo en la biblioteca de la aplicación.

Para la descomposición del texto en palabras se hace uso del BufferdReader el cual toma cada linea del texto, esta es enviada posteriormente al método que separa la linea en palabras y así con cada linea. Finalmente se procede con lo descrito en los demás algoritmos.

* Es necesario hacer énfasis en que la creación de cada documento en una versión en txt, es solo para uso de la visualización en interfaz.

### Cargar una Carpeta
En el momento de cargar una carpeta esta es copiada vacía en la biblioteca de la aplicación. Por consiguiente a eso se toma todos los archivos dependientes de ella.

Si se detecta que el archivo dependiente es txt, pdf o docx, son enviados a sus respectivos métodos de indización, con la excepción de que lar ruta donde se copiarán ya no es la biblioteca, sino la copia de la carpeta seleccionada. Por otro lado si se detecta que la carpeta posee otra carpeta, se hace una llamada recursiva al mismo algoritmo, solo que ahora con la ruta de la carpeta padre.

## Interacción con la Biblioteca
Esta parte de los algoritmos se divide en dos partes muy importantes, la lógica que permite eliminar el documento y la lógica que permite modificar el documento.

### Eliminar Documento
La interfaz nos da la posibilidad de obtener un menú con los documentos que se desean eliminar (MenuItem). La lógica funciona de la siguiente manera. Al seleccionar el documento que se desea eliminar (es decir el item correspondiente a este) este es usado para buscar en que documento (instancia) se encuentra, esto para identificar que documento se va a eliminar.

Una vez con el documento se toma sus datos para ser eliminados de cualquier otro dato del que dependa (resultados, TreeView...). Una vez que pasa esto se procede a eliminarlo de la biblioteca y se borra la instancia del documento.

### Modificar un Documento
Del mismo modo que con el eliminar la interfaz provee una lista de los documentos que se pueden modificar y estos items también son utilizados para identificar con qué instancia se desea trabajar. Una vez que se tiene el documento, de este es tomado el url del documento txt, con eso se despliega una nueva interfaz que posee un text field con un texto predeterminado (texto que fue tomado del documento).

En esa interfaz se puede hacer las modificaciones que se desee en el texto del documento. Cuando ya se deja de trabajar en él, se presiona el botón guardar lo que desencadena una serie de acciones. En primera instancia toma el documento y borra todo su contenido, posterior toma lo que se encuentre en el text Field y lo transcribe al documento, para después hacer un recálculo del árbol de dicho documento. 

## Búsquedas
La lógica para las búsqueda se divide en dos, la búsqueda por palabra y la otra es por frase.

### Búsqueda por Palabra 
Este algoritmo comienza tomado la palabra que se desea buscar y posicionandola en una variable. En segunda instancia toma la lista de documentos y por cada documento toma su árbol.

Cuando ya se tiene el árbol, lo que se hace es consultar si la palabra se encuentra en el árbol, si este es el caso, se buscar la palabra que va a retornar la instancia de la palabra y la lista de ocurrencias. Todos estos datos son enviados a un método que se va a encargar de tomar todos los datos y mostrarlos en interfaz, por cada ocurrencia de esta palabra.

### Búsqueda por Frase
El algoritmo recorre cada uno de los documentos almacenados en la biblioteca y revisa si la primer palabra y la ultima están contenidas en el árbol que posee documento si la encuentra significa que la frase está en el documento por lo tanto procede a subrayarla.
También se realiza una búsqueda de cada una de las palabras que contiene la frase, revisando si están en el árbol del documento y en el caso que aparezcan subrayarla cuantas veces sea necesario

## Ordenamiento 
### RadixSort 
Se realizó el algoritmo de ordenamiento radixSort el cual se modificó para que trabajara con una lista de Documentos y el parametro de ordenamiento es el nombre y para poder ordenarla se aplica el algoritmo strtoint el cual toma el nombre y lo transforma a un numero que se puede comparar
### BubbleSort 
Se realizo  un bubble sort que se modificó para que trabajara con una lista de Documentos y el parametro de ordenamiento es la y para poder ordenarla se aplica el algoritmo strtoint el cual toma la fecha para tranformarla en un numero que se puede comparar
### QuickSort 
Se realizó el algoritmo de ordenamiento quickSort el cual se modificó para que trabajara con una lista de Documentos el cual ordena la lista de docuemtos según su tamaño.

## String to Int
Es un algoritmo que toma un string y va recorriendo los caracteres de este para tomar su valor en asccii, convierte este numero a un string y lo concatena hasta tener un string con solo numeros el cual luego se castea a un integer para poder tener el valor que represente ese string