### Obtención de datos de otras entidad por medio de relaciones
Se utilizó un algoritmo comparativo entre entidades y relaciones para obtener los registros requeridos o pedidos por las aplicaciones web y movil, para ello se realizo de la siguiente forma:
1. primero se creo una relación donde queda registrado las llaves claves de cada entidad.
2. Cada vez que se realizaba un una conexión entre ambas entidades se crea un registro con los valores de las llave clave de cada entidad relacionada.
3. cuando una entidad requiere de datos de la otra entidad se realiza una busqueda por comparación entre los registros de la primera entidad y su relación y se obtienen todos los registros de la relación que contienen el o los identificadores de cada registro.
4. Se utilizan los identificadores de la segunda entidad guardados para realizar una busqueda comparitiva en la segunda relación para obtener los registros que contienen dicho identificador.
5. Se puede realizar los primeros 4 pasos las cantidades necesarias para obtener los datos de una entidad respecto a otra con una profundidad de n relaciones para n repeticiones.