La implementación de clases, objetos, constructores.
La programación orientada a objetos (POO) es un paradigma fundamental de la informática moderna. Se basa en la creación de “objetos” que contienen datos (atributos) y comportamientos (métodos). Las clases sirven como plantillas para crear estos objetos, definiendo sus características comunes. Los constructores son métodos especiales responsables de inicializar objetos cuando se crean.

Clases:
Definición: Una clase es un modelo o plantilla que describe las características y el comportamiento de un grupo de objetos relacionados. Funciona como modelo para la construcción de objetos individuales.

Las clases se componen de:

Atributos: Propiedades que almacenan datos específicos de cada objeto.

Métodos: Funciones que definen el comportamiento de los objetos, operando sobre sus atributos.

Ejemplo: una clase "Coche" podría tener atributos como "color", "marca", "modelo" y métodos como "arrancar ()", "acelerar ()" y "Frenar ()".

Objetos:

Definición: Un objeto es una instancia concreta de una clase. Es una entidad individual con sus propios valores de atributos y puede ejecutar los métodos definidos en la clase.

Creación: Los objetos se crean utilizando el operador new seguido del nombre de la clase y, entre paréntesis, los valores iniciales de sus atributos solo si se definen constructores con parámetros.

Ejemplo: Un objeto "miCarro" de la clase "Carro" podría tener los valores de atributo "color: rojo", "marca: Toyota" y "modelo: Corolla".

Constructores:

Definición: Un constructor es un método especial que se llama automáticamente al crear un objeto. Su función principal es inicializar los atributos del objeto con valores predeterminados o valores especificados durante la creación.
Características:

Nombre: El nombre del constructor creado debe ser el mismo que el nombre de la clase creada inicialmente.
Inicialización: Se encargan de asignar valores iniciales a los atributos del objeto.
Sobrecarga: se pueden definir varios constructores con diferentes listas de parámetros para inicializar objetos de diferentes maneras.

Ejemplo: La clase "Carro" podría tener dos constructores: uno sin parámetros para inicializar valores predeterminados y otro con parámetros para especificar valores personalizados al crear el objeto.


Uso de estructuras de datos en lenguaje de programación Python (list y tuple)

Las estructuras de datos son componentes fundamentales en la programación, permitiendo organizar y manipular información de manera eficiente. En Python, dos estructuras de datos ampliamente utilizadas son las listas y las tuplas. Si bien comparten similitudes, también presentan diferencias notables que las hacen adecuadas para distintos propósitos.
Listas:

Definición: Las listas son colecciones ordenadas y mutables de elementos. Pueden almacenar una variedad de tipos de datos, incluyendo números, cadenas de texto, booleanos e incluso otras listas.

Características:

Modificalidad: Los elementos de una lista se pueden modificar, agregar o eliminar después de su creación.

Acceso: Se accede a los elementos de una lista mediante su índice (posición) entre corchetes [].
Operaciones: Admiten una amplia gama de operaciones como agregar (append ()), insertar (insert ()), eliminar (remove ()), ordenar (sort ()), entre otras.

Ejemplo: Una lista marcas = ["Nestlé", "Coca Cola", "Rexona"] almacena tres marcas y permite operaciones como agregar "Fanta" al final o eliminar "Rexona".

Tuplas:
Definición: Las tuplas son colecciones ordenadas e inmutables de elementos. Similar a las listas, pueden almacenar diversos tipos de datos.

Características:

Inalterabilidad: Los elementos de una tupla no se pueden modificar una vez creada la tupla.

Acceso: Se accede a los elementos de una tupla mediante su índice (posición) entre corchetes [].

Operaciones: Las operaciones disponibles son más limitadas que en las listas, principalmente se enfocan en la lectura y extracción de datos.

Ejemplo: Una tupla colores = ("rojo", "verde", "azul") almacena tres colores y no permite modificar su contenido.

Bibliografía: 

Real Python. (n.d.). Python Lists. Real Python. Recuperado el 29 de mayo de 2024, de https://realpython.com/python-lists-tuples/
