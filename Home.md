# Evaluación de expresiones matemáticas 

## Breve descripción del problema.

Este proyecto consiste en construir una calculadora que evalúa expresiones de longitud arbitraria. Con
ese fin se utilizará un árbol de expresión binaria. La calculadora solo realizará operaciones algebraicas
simples (+, -, *, /,%), pero podrá manejar expresiones de cualquier longitud correctamente colocando la
expresión en un árbol de expresiones binarias y luego evaluando el árbol de expresiones.

## Diagrama de clases.

![diagrama de clases](https://i.ibb.co/khPRCWK/Diagrama-calculadora-drawio.png)

## Descripción de las estructuras de datos desarrolladas.

* Arrays: arrays o listas de n tamaño para mantener el orden de datos y facilitar la lectura de los mismos

* Binary tree: se usa para el procesamiento de operaciones en orden correcto, la raiz es la ultima operacion a realizar

* CSV: para el almacenamiento del historial de operaciones de facil acceso

## Descripción detallada de los algoritmos desarrollados

* Lectura de expresiones: Para ordenar las operaciones que itroduce el usuario leemos el input de la pagina y procesamos caracter por caracter detectando donde hay una operacion, un numero o un paréntesis, y según venga la entrada así se formaría el orden de operación.

* Creacion del Binary tree: A la hora de ordenar las operaciones estas se colocan en un array en orden de forma que se pueden crear los nodos del arbol desde la raiz siendo la ultima expresion a realizar y las hojas las primeras en realizarse. Se crean de forma iterativa para ahorrar tiempo de respuesta

## Problemas encontrados en forma de bugs de github: En esta sección se detalla cualquier problema que no se ha podido solucionar en el trabajo.

1. Grandes problemas con la comunicacion de la aplicacion web y el servlet, mayormente por el ide que no posee framework para JVM lo que vuelve mas complicado el desarrollo de una web app

2. Problemas para almacenar el documento en el csv.

