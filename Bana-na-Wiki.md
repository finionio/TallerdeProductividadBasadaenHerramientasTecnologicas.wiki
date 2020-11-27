Welcome to the TallerdeProductividadBasadaenHerramientasTecnologicas wiki!

Descripción del problema

No hay problema, pero tampoco hay optimización, entonces, esto funge como un problema. Empezar un negocio , puede, y debe ser al principio algo rudimentario. Uno puede identificar clientes constantes conforme ellos van comprando en un negocio, pero cuando se tiene una gran cartera de clientes constantes, entonces la personalización podría ser mucho más compleja. Se requiere monitorear los ingreso y la posibilidad de generación de facturas, en caso de ser requeridas.

Solución

La implementación de un sitio para redirigir las ventas, una liga en la biografia de la cuenta de Bana-na, para redirigir los pedidos a través de ese sitio en Internet. Donde se muestra campos en donde se tengan que especificar datos particulares como dirección, nombre completo, correo y comentarios adicionales al pedido. Sin embargo, el resto de selección de productos de panquecitos será ponderado por un seleccionador de items, tipo interfaz de rappi, donde solo se escogen los productos y se indica la cantidad, más un comentario adicional por objeto. Estos pedidos generan una notificación vía mail y un indicador de pedidos para cuentas de administradores dentro del sitio.

Arquitectura

Los requisitos del sistema a desarrollar, constan del uso de una computadora para mantenerla como un servidor, donde en él, se tendrá el backend desarrollado en Java, así como toda la arquitectura de datos. Una vez descargado el repositorio, se puede observar una distribución de carpetas con los contenidos de sitios web (Web Pages) donde allí, se encuentran los archivos jsp y html, esto opera en conjunción con los archivos de la carpeta web-INF, especialmente el uso del archivo dispatcher-servlet.xml; al nivel de la carpeta Web Pages, está la carpeta con los contenidos de los paquetes, que en ellos se encuentran mis controladores, wrappers, y conexiones a la base de datos. Especialmente, dentro de la carpeta controller, se encuentra el archivo java "Controlador.java". Este archivo, junto con dispatcher-servlet.xml, administran el redireccionamiento de peticiones html, por lo tanto dando el mayor control a todo el Backend del proyecto.


