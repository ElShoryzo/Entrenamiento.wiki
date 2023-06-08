# Definición
Es un ORM (Mapeo objeto-relacional) desarrollado por Microsoft. Su objetivo principal es facilitar el acceso y manipulación de datos en aplicaciones .NET al proporcionar una capa de abstracción sobre la base de datos.
Permite a los desarrolladores trabajar con datos en forma de objetos y clases en lugar de interactuar 
directamente con el lenguaje de consulta estructurado (SQL) y las tablas de la base de datos. Esto simplifica el desarrollo de aplicaciones al proporcionar una forma más intuitiva de trabajar con los datos.

# Funcionamiento
Se basa en el mapeo entre las entidades de la aplicación y las tablas de la base de datos. A través de anotaciones o configuraciones en tiempo de ejecución, se establece cómo se relacionan las propiedades de las entidades con las columnas de la base de datos. 

# Beneficios y características
## Abstracción de datos
Permite trabajar con entidades y objetos en lugar de escribir consultas SQL directamente. Esto proporciona un nivel de abstracción que facilita el desarrollo y el mantenimiento del código.

## Generación automática de consultas
Traduce las consultas realizadas sobre las entidades en consultas SQL correspondientes, evitando la necesidad de escribir manualmente las consultas. Nos permite utilizar LINQ para obtener datos de la base de datos. El proveedor de la base de datos traducirá las consultas LINQ al lenguaje de consultas especifico para la base de datos. Además, permite ejecutar SQL puro en las consultas.

## Control de cambios
Realiza un seguimiento de los cambios realizados en las entidades y genera automáticamente las instrucciones SQL necesarias para reflejar esos cambios en la base de datos. Ejecuta los comandos INSERT, UPDATE, y DELETE en la base de datos basándose en los cambios en las entidades cuando se llama al método SaveChanges(), también existe su versión asíncrona SaveChangesAsync().

## Relaciones entre entidades
Facilita el trabajo con relaciones complejas entre entidades, como relaciones uno a uno, uno a muchos y muchos a muchos. Estas relaciones se definen mediante propiedades de navegación en las entidades.

## Migraciones de base de datos
Ofrece herramientas para realizar migraciones de base de datos, lo que permite gestionar cambios en el esquema de la base de datos a lo largo del tiempo de forma automatizada.

## Multiplataforma
Puede ser ejecutado en Windows, MacOS y Linux.

## Concurrencia
Protege de forma predeterminada los cambios de sobrescribir datos hechos por diferentes usuarios. Es decir, tiene la capacidad de gestionar y controlar el acceso simultáneo de múltiples usuarios o procesos a la misma información almacenada en la base de datos.

## Transacciones
Utiliza manejo de transacciones automático por lo que se pueden agrupar estas operaciones de la base de datos.

## Caché
Consultas repetidas retornarán datos del caché en lugar de hacer repetidas consultas a la base de datos.

# Clases contextuales
Clase derivada de System.Data.Entity.DbContext. Se utiliza para realizar consultas o hacer cambios en los registros de una base de datos. También se utiliza para configurar clases de dominio, mapeos, caché, transacciones, etc.

# Mapping
Proceso de establecer la correspondencia entre las entidades de la aplicación y las tablas de la base de datos. Entity Framework admite dos tipos de mapeo.
## Mapeo por convención
utiliza convenciones predefinidas para inferir la correspondencia entre las entidades y las tablas de la base de datos. Por ejemplo, si tienes una clase llamada "Producto" en tu aplicación y una tabla llamada "Productos" en la base de datos, Entity Framework inferirá automáticamente la correspondencia entre ellas. También puede inferir las relaciones entre tablas en función de los nombres y las convenciones de nomenclatura.

## Mapeo explícito
Para tener un control más preciso sobre el mapeo, Entity Framework también permite realizar un mapeo explícito utilizando anotaciones o configuraciones en tiempo de ejecución. Estas anotaciones se colocan en las clases o propiedades y permiten establecer cómo se relacionan con las tablas y columnas de la base de datos. Algunas de las anotaciones más comunes son:
* '[Table("NombreTabla")]': Especifica el nombre de la tabla asociada a una entidad.
* '[Column("NombreColumna")]': Especifica el nombre de la columna asociada a una propiedad de una entidad.
* '[Key]': Indica que una propiedad es una clave primaria.
* '[ForeignKey("NombrePropiedad")]': Establece una relación de clave foránea con otra entidad.

# Tipos de entidades
## POCO
Las entidades POCO (Plain Old CLR Object) son clases simples y livianas que representan las entidades del dominio en una aplicación. Estas clases no tienen ninguna dependencia directa con Entity Framework y no requieren que hereden de una clase base específica o implementen interfaces especiales. Son utilizadas como modelos de datos y se corresponden directamente con las tablas de la base de datos. Cada propiedad de la entidad POCO mapea a una columna en la tabla. Entity Framework utiliza convenciones de nomenclatura y atributos para establecer las relaciones entre las entidades y las tablas. Brindan flexibilidad y facilidad de uso, ya que se pueden crear y manipular sin ninguna restricción específica de Entity Framework. Esto permite que las entidades sean independientes del framework, lo que facilita la prueba unitaria y el mantenimiento del código.

## Dynamic Proxy
Es una característica de Entity Framework que se utiliza para agregar comportamiento adicional a las entidades POCO en tiempo de ejecución. Cuando se utiliza el enfoque de "Proxy" en Entity Framework, se generan clases proxy dinámicamente en tiempo de ejecución que se derivan de las clases POCO. Se utilizan para interceptar las llamadas a propiedades y métodos de las entidades, lo que permite habilitar ciertas características de Entity Framework, como el seguimiento de cambios, lazy loading y notificaciones de cambio automático. El Dynamic Proxy actúa como un intermediario entre el código de la aplicación y las entidades POCO, agregando funcionalidad adicional. Las características que debe de cumplir una entidad POCO para pasar a ser una entidad POCO Proxy son las siguintes:
* La clase debe ser declarada con acceso público.
* La clase no debe estar sellada.
* La clase no debe ser abstracta.
* Cada propiedad de navegación debe estar declarada como pública y virtual.
* Cada propiedad de colección debe ser ICollection<T>
* La opción ProxyCreationEnabled no debe estar en false (el valor predeterminado el true) en la clase contextual.

# Estados de entidades
La API de Entity Framework mantiene el estado de cada entidad durante su ciclo de vida. Cada entidad tiene un estado basado en la operación ejecutada en la misma en la clase contextual. Los estados de entidades son representados por un enum. Los valores son los siguientes:
1. Agregado
2. Modificado
3. Eliminado
4. Sin alterar
5. Separado

# Enfoques
En Entity Framework, hay diferentes enfoques de desarrollo que se pueden utilizar según las necesidades y preferencias del proyecto.

## Enfoque basado en Database-First
Se parte de una base de datos existente y se genera el modelo de entidades y el contexto de Entity Framework a partir de esa base de datos. Este enfoque es útil cuando se trabaja con bases de datos preexistentes.

## Enfoque basado en Code-First
El modelo de entidades y las clases se definen primero en código, y luego Entity Framework genera el esquema de la base de datos a partir de ese código. El desarrollador tiene un control total sobre la definición de las entidades y las relaciones entre ellas. Este enfoque es útil cuando se desea tener un mayor control sobre el diseño del modelo y se prefiere definirlo mediante código.

## Enfoque basado en Model-First
Se utiliza un diseñador visual para crear el modelo de datos de la aplicación mediante diagramas y herramientas visuales. A partir de este modelo, Entity Framework genera automáticamente el esquema de la base de datos y las clases de entidades correspondientes. Este enfoque es útil cuando se desea definir el modelo de datos de forma visual y generar el esquema de la base de datos y las entidades a partir de él.

# Persistencia
Capacidad de almacenar la información de manera duradera, incluso después de que se haya finalizado una operación o se haya apagado el sistema. Es un concepto fundamental en el diseño y funcionamiento de las bases de datos, ya que garantiza la integridad y disponibilidad de los datos a largo plazo.

## Escenario conectado
Las entidades están vinculadas directamente al contexto de Entity Framework y se mantienen en un estado conectado mientras el contexto está activo. Esto significa que las entidades se cargan desde la base de datos, se modifican y se guardan nuevamente en la base de datos mientras el contexto está disponible. Este enfoque es útil cuando se trabaja con datos en tiempo real, se necesita acceso constante a la base de datos y la base de datos es local.
> Ventajas
* Rápida ejecución.
* El contexto lleva un seguimiento automático de los cambios realizados en las entidades y genera automáticamente las instrucciones SQL necesarias para sincronizar esos cambios con la base de datos. Esto incluye la detección de nuevas entidades, actualización de entidades modificadas y eliminación de entidades eliminadas.
> Desventajas
* Al estar el contexto en ejecución la conexión con la base de datos se mantiene abierta.
* Utiliza muchos recursos.

## Escenario desconectado
Las entidades se cargan desde la base de datos en un contexto de Entity Framework, pero luego se desconectan del contexto. Esto significa que las entidades no están vinculadas al contexto y no se realizan cambios en la base de datos mientras el contexto está activo. En cambio, las entidades se modifican en memoria y luego se vuelven a conectar al contexto cuando es necesario guardar los cambios en la base de datos. Es útil al trabajar con bases de datos remotas.

> Ventajas
* Se puede trabajar con datos sin conexión, como en aplicaciones móviles o en escenarios de sincronización de datos. Permite cargar datos de la base de datos, desconectarlos y realizar cambios en memoria sin una conexión activa a la base de datos. Luego, cuando se establece una conexión, los cambios se pueden aplicar a la base de datos utilizando métodos como Attach() y Update().
* Utiliza menos recursos comparado al escenario conectado.
* La conexión con base de datos no se mantiene abierta.

> Desventajas
* Es responsabilidad del desarrollador administrar los cambios en las entidades y asegurarse de que los cambios se sincronicen correctamente con la base de datos cuando se vuelven a conectar al contexto. Por lo que se necesita establecer el estado adecuado a cada entidad antes de guardar.
* Rendimiento más lento en comparación al escenario conectado.