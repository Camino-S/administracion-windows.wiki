# Crear archivos

## Crea un archivo en blanco de cualquier tipo.

~~~
    type nul > nombrearchivo.ext
~~~

## Crea un archivo que contenga algún texto. 
Si no quieres crear un archivo que tenga algún texto, pasa al siguiente paso. Sigue estos pasos para crear un archivo de texto sin formato en el que puedas escribir:

Forma 1:
~~~
copy con archivodeprueba.txt
~~~

* Escribe copy con archivodeprueba.txt, pero reemplaza archivodeprueba con el nombre de archivo deseado.
* Presiona Enter.
* Escribe el texto que desees. Este es un editor de texto rudimentario, pero es bueno para crear notas rápidas o código. Puedes usar la tecla Enter mientras escribes para moverte a la siguiente línea si deseas.
* Presiona las teclas Ctrl + Z cuando termines de editar el archivo. Esto guardará todo lo que hayas escrito dentro del archivo.
* Presiona la tecla Enter. Verás las palabras "1 archivo(s) copiado", lo que significa que el archivo ahora está guardado con el nombre que creaste.

Forma 2: 
* Otra forma de hacerlo es ejecutar este comando: echo ingresa tu texto aquí > nombredearchivo.txt.

# Eliminar archivos

~~~
    del nombredelarchivo.ext
~~~

Sintaxis

~~~
del [/p] [/f] [/s] [/q] [/a[:]<attributes>] <names>
erase [/p] [/f] [/s] [/q] [/a[:]<attributes>] <names>
~~~

Parámetro | Descripción
-- | --
<names> | Especifica una lista de uno o varios archivos o directorios. Los caracteres comodín se pueden usar para eliminar varios archivos. Si se especifica un directorio, se eliminarán todos los archivos del directorio.
/p | Solicita confirmación antes de eliminar el archivo especificado.
/f | Fuerza la eliminación de archivos de solo lectura.
/s | Elimina los archivos especificados del directorio actual y de todos los subdirectorios. Muestra los nombres de los archivos a medida que se eliminan.
/q | Especifica el modo silencioso. No se le pedirá confirmación de eliminación.
/a[:]<attributes> | Elimina archivos basados en los siguientes atributos de archivo:r Archivos de solo lecturah Archivos ocultosi Not content indexed filess Archivos del sistemaun archivo listo para el archivadoL Puntos de reanálisis- Se usa como prefijo que significa "not".
/? | Muestra la ayuda en el símbolo del sistema.


**Comentarios**

* Si usa el del /p comando , verá el siguiente mensaje:

> * FileName, Delete (Y/N)?

* Para **confirmar** la eliminación, presione **Y**. Para **cancelar** la eliminación y mostrar el siguiente nombre de archivo (si especificó un grupo de archivos), presione **N**. Para **detener** el comando del , presione **CTRL+C**.

* Si especifica carpetas específicas en el <names> parámetro , también se eliminarán todos los archivos incluidos. Por ejemplo, si desea eliminar todos los archivos de la carpeta \work , escriba:

~~~
del \work
~~~
* Puede usar caracteres comodín (* y ?) para eliminar más de un archivo a la vez. Sin embargo, para evitar eliminar archivos involuntariamente, debe usar caracteres comodín con precaución. Por ejemplo, si escribe el siguiente comando:

~~~
del *.*
~~~
El comando del muestra el siguiente símbolo del sistema:

> * Are you sure (Y/N)?

* Para **eliminar todos** los archivos del directorio actual, presione **Y** y, a continuación, presione **ENTRAR**. Para **cancelar** la eliminación, presione **N** y, a continuación, presione **ENTRAR**.

~~~
 Nota

Antes de usar caracteres comodín con el comando del , use los mismos caracteres comodín con el comando dir para enumerar todos los archivos que se eliminarán.
~~~~
