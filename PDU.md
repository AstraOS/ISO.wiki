

**Iteración 1**

Después de analizar el enunciado del problema y haber definido algunos de los requisitos hemos llegado a la conclusión que lo más lógico sería crear primero la posibilidad de manejar las mesas del restaurante.
Esto lo conseguimos implementando primero el caso de uso  gestión de mesas que corresponde con la visualización y los controles elementales que se esperan sobre las mesas del restaurante.
Creamos las clases JefeSala ,GestorSala  e IU_SALA. 


**Iteración 2**

En esta iteración acabamos todas las funcionalidades de las que dispone el jefe de sala en cuanto al control de las mesas y sus opciones.También empezamos a desarrollar la interfaz del camarero .
Añadimos más funcionalidades a GestorSala  y creamos IU_CAMARERO.


**Iteración 3**
En la tercera iteración  hemos visto la necesidad de empezar a darle forma al trabajo de los camareros ya que ellos tendrán una amplia gama de funcionalidades.
Empezaremos por asignar las mesas a los camareros.
Acabamos la clase GestorSala con todas sus especificaciones y creamos las clases Camarero y Mesa. Con estas clases tendrémos el esqueleto para empezar a añadir funcionalidades y posibilidades a los camareros.


**Iteración 4**

Seguimos trabajando en el camarero.Esta vez le añadimos la posibilidad de seleccionar la mesa en la que se encuentra atendiendo.
Esto lo conseguimos ampliando IU_Camarero y creando GestorCamareros que será la clase que engloba las funcionalidades del camarero.
También observamos la necesidad de crear una nueva clase llamada CamareroMesa para controlar de manera mas sencilla que mesas tiene cada camarero, sustituyendo éste nuestro antiguo método.


**Iteración 5**

Para seguir con nuestro objetivo de mejorar las opciones de los camareros, les  añadimos más funcionalidades . En esta iteración les permitiremos gestionar en qué estado se encuentra la mesa para así permitirnos prever y controlar mejor los turnos de las comidas y cenas.
Añadimos funcionalidades a GestorCamareros y  IU_CAMARERO.

**Iteración 6**

Antes de seguir añadiendo más funciones al programa necesitamos establecer la correcta conexión y uso de la base de datos del programa ya que están requeridos para las próximas iteraciones.Haremos por tanto la actualización de la base de datos
Creamos las siguientes clases IU_ALMACEN, GestorAlmacen y Agente.


**Iteración 7**

Una vez establecida correctamente el funcionamiento de la base de datos procedemos a crear las funcionalidades más apegadas a esta.El principal foco de trabajo en esta iteración es la actualización del stock del almacén y las previsiones de consumo de ingredientes para las semana, en función del historial de pedidos.
Creamos las clases IU_COCINA,GestorCocina,Ingredientes y Platos.También añadiremos más funciones a GestorAlmacen.


**Iteración 8**

Una vez realizadas las tareas correspondientes a la base de datos y su correcta gestión y manipulación volvemos a las funciones del camarero.Esta vez implementaremos la posibilidad de que el camarero tome la comanda a los comensales.
Para ello creamos la clase Comanda y añadiremos mas funcionalidades a GestorCamareros. También seguimos trabajando en IU_CAMARERO para la correcta integración de las nuevas funcionalidades.


**Iteración 9**

Para poder seguir adelante con la comanda, el siguiente paso es comprobar con la información que tenemos sobre el contenido de ingredientes de nuestro almacén ,que es factible realizar el pedido del cliente.
En esta iteración nos dedicamos a mejorar la clase GestorCamareros


Iteración 10

Una vez realizada la comprobación y dado el visto bueno a la comanda lo siguiente es enviarla a cocina y a barra para que se elabore el pedido del comensal.
Esto lo conseguimos creando la clase CamareroBarra y añadiendo mas funciones  GestorCamareros y GestorCocina. Seguimos mejorando IU_CAMARERO par adaptarlo a nuevas necesidades en el desarrollo.


**Iteración 11**

El último paso en todo restaurante es siempre la cuenta, y eso mismo haremos nosotros.En esta iteración creamos todo lo necesario para gestionar e imprimir la cuenta del cliente.
Creamos la clase Cuenta y añadimos las ultimas funcionalidades a GestorCamreros. Como hemos venido viendo añadiremos mejoras a IU_CAMARERO para acabar de disponer de todas las funcionalidades por usar, de una manera sencilla y clara.


A continuacion estan el diagrama de clases resultante de las iteraciones.
https://drive.google.com/open?id=1ehi6-VLwjaJ9tRTpKpOQxmCv8qhj1EmN