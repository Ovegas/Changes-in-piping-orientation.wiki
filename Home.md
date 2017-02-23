Esta herramienta desarrollada en Visual Studio 2015 (Visual Basic) ayuda a cambiar el sentido de orientación de aquellas tuverías que han sido mal trazadas desde el propio entorno de Epanet, o por haber importado una red desde los entornos de AutoCAD, GIS, Bases de datos, etc.

Desde el propio Epanet es posible ir cambiándolas una a una, ¿pero que sucedería si tenemos cientos de ellas?. La condición que se ha utilizado para reconocer si una tubería tiene el sentido de orientación cambiado es mediante el valor del caudal de circulanción. Si en una tubería, en valor del caudal de circulación es siempre negativo en todos los instantes de tiempo de la simulación, decimos que esa tubería debe cambiarse su sentido de orientación.

Como resultado se obtiene otro fichero inp de epanet, que se guarda en la misma carpeta donde se encuentra el fichero inp original pero con un nombre distinto.

Se ha añadido dos ficheros inp de ensayos (prueba.inp y Red1_SI.inp) para su comprobación. Por ahora, la herramienta modifica la orientación de las tuberías, pero que podría extenderse también para Bombas y Válvulas.