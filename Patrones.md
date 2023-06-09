# Patrón fábrica
Es un patrón de creación utilizado en programación para crear objetos de forma abstracta. Proporciona una interfaz para crear objetos, pero permite a las clases concretas decidir qué tipo de objeto crear. Este patrón permite desacoplar la creación de objetos de su implementación, lo que mejora la flexibilidad y la capacidad de mantenimiento del código.

El patrón de fábrica nos proporciona varios beneficios. Permite el principio de apertura/cierre (Open/Closed Principle) ya que podemos agregar nuevos productos concretos y creadores sin modificar el código existente. Además, favorece la modularidad, el desacoplamiento y la reutilización del código.

# Patrón repositorio
Ampliamente utilizado en el desarrollo de software para gestionar la persistencia de datos. Este patrón separa la lógica de negocio de la forma en que los datos se almacenan y acceden a ellos, proporcionando una abstracción que permite manipular los datos de manera independiente de su origen.

Centraliza y encapsula la lógica de acceso a datos en un solo lugar, lo que facilita su mantenimiento y evolución. Además, proporciona una abstracción que permite cambiar fácilmente el origen de datos sin afectar la lógica de negocio. Por ejemplo, si decidimos cambiar de una base de datos relacional a una base de datos NoSQL, solo tendríamos que actualizar la implementación del repositorio sin modificar el resto del código.