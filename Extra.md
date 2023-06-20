# Token JWT
Compuesto de
* Header
* Payload
* Signature (Anteriores encriptados)

# Authentication
Se declara los parámetros que se van a verificar, si son true, se declaran los valores para dichas verificaciones.

# OAuth
Protocolo de autorización utilizado para permitir que las aplicaciones accedan a recursos protegidos en nombre de un usuario sin necesidad de compartir sus credenciales de acceso. Proporciona un mecanismo seguro y estándar para la autenticación y autorización entre servicios en línea.

Se utiliza ampliamente en plataformas en línea, como redes sociales, servicios de correo electrónico y sistemas de gestión de archivos, donde los usuarios pueden autorizar a otras aplicaciones a acceder a su información de forma segura y controlada.

El flujo básico de OAuth involucra a tres partes principales: el usuario, el proveedor de servicios y el cliente. 

## Flujo
1. El usuario solicita acceder a una aplicación o servicio que requiere autorización, generalmente a través de un navegador web o una aplicación móvil.

2. El cliente, que es la aplicación o servicio al que el usuario desea acceder, solicita autorización al proveedor de servicios en nombre del usuario. El proveedor de servicios es responsable de alojar los recursos protegidos a los que se desea acceder.

3. El proveedor de servicios, al recibir la solicitud de autorización, autentica al usuario y verifica sus credenciales. Una vez autenticado, el proveedor de servicios solicita al usuario que apruebe el acceso solicitado por el cliente.

4. Si el usuario da su consentimiento, el proveedor de servicios genera un token de acceso que representa los permisos otorgados y lo entrega al cliente. Este token es una credencial que permite al cliente acceder a los recursos protegidos en nombre del usuario, pero sin revelar las credenciales del usuario al cliente.

5. El cliente utiliza el token de acceso para solicitar acceso a los recursos protegidos al proveedor de servicios. El token es enviado en cada solicitud para verificar la autorización del cliente.

6. El proveedor de servicios verifica el token de acceso para asegurarse de que sea válido y que los permisos necesarios estén incluidos. Si el token es válido, el proveedor de servicios devuelve los recursos solicitados al cliente.

# OpenID
Protocolo de autenticación en línea que permite a los usuarios iniciar sesión en múltiples sitios web y aplicaciones utilizando una única identidad digital. A través de OpenID, los usuarios pueden utilizar sus credenciales de autenticación de confianza en un proveedor de identidad para acceder a diferentes servicios en línea sin la necesidad de crear y recordar múltiples conjuntos de credenciales.Se basa en el concepto de "proveedor de identidad" y "consumidor de identidad". 

## Flujo
1. El usuario elige un proveedor de identidad de confianza que admita OpenID. Los proveedores de identidad populares incluyen Google, Facebook, Twitter, entre otros.

2. Cuando el usuario intenta iniciar sesión en un sitio web o una aplicación que es un "consumidor de identidad" (también conocido como "relying party"), selecciona la opción de inicio de sesión a través de OpenID y proporciona la URL del proveedor de identidad que eligió.

3. El consumidor de identidad redirige al usuario al proveedor de identidad especificado, junto con una solicitud para autenticar al usuario.

4. El proveedor de identidad autentica al usuario utilizando sus propios mecanismos de autenticación, como nombre de usuario y contraseña, autenticación de dos factores, etc.

5. Una vez autenticado, el proveedor de identidad genera un token de identidad único y confiable que representa la identidad del usuario y lo entrega al consumidor de identidad.

6. El consumidor de identidad verifica la validez del token de identidad con el proveedor de identidad para asegurarse de que no haya sido falsificado y de que proviene de una fuente confiable.

7. Si la verificación es exitosa, el consumidor de identidad confía en el proveedor de identidad y permite que el usuario acceda al sitio web o la aplicación sin requerir ninguna autenticación adicional.

# Identity Server
Servidor de autenticación y autorización de código abierto que se utiliza para agregar capacidades de seguridad a aplicaciones web y servicios API. Proporciona una solución centralizada y confiable para la gestión de identidades y la implementación de estándares de seguridad como OpenID Connect y OAuth 2.0. Actúa como un intermediario de confianza entre los usuarios, las aplicaciones y los recursos protegidos. Su objetivo principal es garantizar la autenticación segura de los usuarios y la autorización adecuada para acceder a los recursos.

## Caracteristicas
### Autenticación
Permite la autenticación de los usuarios utilizando varios mecanismos, como el nombre de usuario y la contraseña, autenticación basada en certificados, autenticación externa mediante proveedores de identidad como Google o Facebook, entre otros. También es compatible con características de seguridad avanzadas, como el bloqueo de cuentas por intentos de inicio de sesión fallidos y la verificación en dos pasos.

### Autorización
Gestiona la autorización de forma centralizada, permitiendo definir políticas de acceso y asignar permisos a los usuarios para acceder a los recursos protegidos. Utiliza el estándar OAuth 2.0 para definir y gestionar tokens de acceso y proporciona una forma flexible de controlar y administrar los derechos de acceso de los usuarios.

### Single Sign-On (SSO)
Ofrece la capacidad de implementar SSO, lo que significa que los usuarios pueden autenticarse una sola vez y luego acceder a varias aplicaciones y recursos protegidos sin tener que autenticarse nuevamente. Esto mejora la experiencia del usuario y simplifica la administración de credenciales.

### Federación de identidad
Permite la federación de identidad, lo que significa que puede confiar en proveedores de identidad externos para autenticar a los usuarios. Esto facilita la integración con sistemas existentes y la autenticación mediante servicios de terceros, como Microsoft Azure Active Directory o servicios SAML.

### Personalización y extensibilidad
Es altamente personalizable y extensible. Proporciona APIs y puntos de extensión que permiten adaptar el comportamiento y la lógica de seguridad según las necesidades específicas de la aplicación. Esto incluye personalizar la interfaz de usuario de inicio de sesión, implementar lógica de negocio personalizada durante el proceso de autenticación y autorización, y agregar nuevos proveedores de identidad.