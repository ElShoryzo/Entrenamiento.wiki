# .NET: Framework vs Core vs Standard
.NET Framework es la implementación original de .NET para aplicaciones de Windows, mientras que .NET Core es una versión más moderna y con capacidad de multiplataforma en diferentes sistemas operativos. Por otro lado, .NET Standard tiene como función establecer uniformidad en el ecosistema .NET. Funciona para crear librerías compatibles entre las diferentes implementaciones de .NET.

## .NET Framework
A diferencia de .NET Core, .NET Framework es un bloque monolítico que ha ido creciendo con el tiempo hasta convertirse en algo difícil de manejar. Además, se distribuye a través paquetes descargables que se instalan en el equipo de forma única, es decir, sólo puede existir una copia a nivel de equipo.
En resumen, Microsoft solamente recomienda utilizar .NET Framework en caso que la aplicación ya esté en .NET Framework o que sea incompatible con .NET Core por temas de tecnologías, librerías, etc.

## .NET Core
.NET Core es una implementación de código abierto y multiplataforma de .NET. Fue lanzado en 2016 y se centra en ser modular, ligero y de alto rendimiento. A diferencia de .NET Framework, .NET Core no depende del sistema operativo y puede ejecutarse en Windows, macOS y Linux. Está optimizado para el desarrollo de aplicaciones modernas, incluyendo aplicaciones web, servicios en la nube y aplicaciones de contenedor. .NET Core también es compatible con ASP.NET Core, un marco de trabajo para el desarrollo de aplicaciones web.
A diferencia de .NET Framework .NET Core está formado por distintas piezas distribuidas a través de paquetes NuGet. De esta forma, las correcciones a bugs o mejoras en componentes concretos pueden distribuirse y actualizarse de forma independiente al resto, sólo actualizando el paquete correspondiente. Aunado a esto, puede estar instalado a nivel de equipo, como .NET Framework, pero también podemos hacerlo a nivel de usuario o incluso a nivel de aplicación y distintas versiones y revisiones pueden convivir sin problemas en el mismo equipo.
Para lograr la compatibilidad con diferentes sistemas operativos, al momento de compilar, ejecutar, testear o publicar aplicaciones .NET Core basta con tener a mano la línea de comandos de cada sistema operativo y utilizar las órdenes de la CLI (Command Line Interface) proporcionada por el framework.

## .NET Standard
Proporciona una forma de escribir bibliotecas portátiles que se pueden usar tanto en .NET Framework como en .NET Core, así como en otras implementaciones de .NET, como Xamarin. La idea detrás de .NET Standard es permitir que las bibliotecas se compartan entre diferentes implementaciones de .NET, lo que facilita la creación de código reutilizable y portátil.
**No habrá nuevas versiones de .NET Standard**, sin embargo, a partir de .NET 5.0 hay completa compatibilidad con todas las versiones de .NET Standard. Las versiones compatibles entre si son las siguientes.
> .NET Standard 1.0 y 1.1:
* .NET Core 1.0+
* .NET Framework 4.5+
> .NET Standard 1.2:
* .NET Core 1.0+
* .NET Framework 4.5.1+
> .NET Standard 1.3:
* .NET Core 1.0+
* .NET Framework 4.6+
> .NET Standard 1.4:
* .NET Core 1.0+
* .NET Framework 4.6.1+
> .NET Standard 1.5 y 1.6:
* .NET Core 1.0+
* .NET Framework 4.6.1 - 4.7.1 (Pueden presentarse problemas)
* .NET Framework 4.7.2+
> .NET Standard 2.0:
* .NET Core 2.0+
* .NET Framework 4.6.1 - 4.7.1 (Pueden presentarse problemas)
* .NET Framework 4.7.2+
> .NET Standard 2.1:
* .NET Core 3.0+