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
Protege de forma predeterminada los cambios de sobreescribir datos hechos por diferentes usuarios. Es decir, tiene la capacidad de gestionar y controlar el acceso simultáneo de múltiples usuarios o procesos a la misma información almacenada en la base de datos.

## Transacciones
Utiliza manejo de transacciones automático