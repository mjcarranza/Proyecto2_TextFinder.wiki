**PROBLEMA:**

Crear una aplicación de escritorio en Java que permite buscar texto en archivos .txt, .pdf y .docx. Una vez que la aplicación ha indizado los documentos, el usuario puede realizar búsqueda de texto. La aplicación muestra los resultados de la búsqueda en todos los documentos y muestra al usuario extractos del documento donde aparece la palabra. El usuario puede ordenar los resultados por Nombre del archivo (Quicksort), fecha de creación (bubblesort) y tamaño (Radixsort) 
 
**Las características principales de la aplicación son las siguientes:** 
 
**1.** 
**Administración de la biblioteca de documentos:** el usuario agrega documentos a la biblioteca. Puede especificar archivos individuales o carpetas con documentos. De igual forma puede eliminar o actualizar documentos previamente agregados a la biblioteca. 

**2.** 
**Indización de la biblioteca:** la aplicación provee una opción para ejecutar la indización de los documentos. La indización consiste en los siguiente: 

**a.** Se parsea cada documento en la biblioteca. 

**b.** Por cada palabra del documento, se inserta en un árbol binario de búsqueda. Cada nodo del árbol tiene dos elementos: la palabra y una lista de ocurrencias. La lista de ocurrencias debe guardar el documento en el que aparece y alguna posición dentro del documento, de forma tal que cuando se busque la palabra, la aplicación pueda mostrar la palabra junto con texto alrededor.  

**3.** 
**Búsquedas de texto:** el usuario puede ingresar un texto para buscar. Puede ingresar una frase y seleccionar buscar cada palabra individual o en frase. La aplicación muestra la palabra o la frase resaltada de un color junto con el texto alrededor. Muestra todas las apariciones en todos los documentos indizados. 

**4.** 
**Abrir documento:** El usuario puede abrir el documento en la posición donde aparecen las ocurrencias desde la aplicación. 