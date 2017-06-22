# Tabla de Contenido
* [Crear cuenta auth0](#crear-cuenta-auth0)
* [Crear cliente no interactivo](#crear-clientes-no-interactivos)
* [Agregar extensión de autorización](#agregar-extension-de-autorizacion)
* [Crear grupo](#crear-grupo)
* [Crear Roles](#crear-roles)
* [Crear permisos](#crear-permisos)
* [Asociar permisos a roles](#asociar-permisos-a-roles)
* [Archivos de configuración  y credenciales](#archivos-de-configuración-y-credenciales) 
* [Propiedades](#propiedades)
* [Autorizar clientes para la extensión](#autorizar-clientes-para-la-extension)
* [Configurar la conexión a base de datos para la cuenta auth0](#configurar-la-conexión-a-base-de-datos-para-la-cuenta-auth0)
* [Consideraciones](#consideraciones) 




## Crear cuenta auth0

Para crear la cuenta con auth0 haga click [aqui](https://auth0.com). 

![dashboard](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/dashboard.png)

Una vez creada la cuenta vaya al dashboard, en el menu lateral izquierdo encontrá la opción clients

![clients](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/clients.png)

En auth0 hay varios tipos de clientes, clasificados en interactivos y no interactivos, los interactivos permiten que la authorización se haga a través del widget de auth0 con un token de autorización. Para los casos en los cuales se utilizan templates de login propios se hacen llamadas a la API de autenticación por intermedio de un cliente no interactivo.

## Crear clientes no interactivos

Para crear un cliente no interactivo haga click en create client y a continuación seleccione non interactive clients

![nointeractive](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/authenticationClient.png)

debe crear dos clientes no interactivos uno que debe llamar **authentication** y otro que se llame **management**

ingrese al cliente que nombró como **authentication** y seleccione **Show advance settings** , dentro de advance settings seleccione **Auth0**, cambie la opción **JsonWebToken Signature Algorithm** para que sea HS256
Utilizaremos este cliente para hacer los llamados al api de autenticación. Para ver mas información del cliente que ha creado, haga click en el nombre del cliente.

## Agregar extensión de autorización

Dirijase al Dashboard y ubique la opción `Extensions` en la barra lateral izquierda. A continuación encontrará las APIs disponibles para extender las funcionalidades de auth0.

![extensions](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/extensions.png)

Elija la extension `Auth0 Extension` 

Esta extension nos permite administrar roles y permisos para los usuarios que se registren en nuestra aplicación, para almacenamiento elija `WebTask Storage`

![storage](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/storage.png)

## Crear grupo

Entre a la extension de autorización  y seleccione **Groups** de la barra lateral. `El nombre que le de al grupo se utiliza para el campo groupName en el archivo auth0.properties` 

![groups](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/groups.png)

## Crear Roles

Habilite la API para clientes no interactivos, haciendo clic en la opción que se despliega debajo del nombre de usuario en la esquina superior derecha.

![enableApi](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/enableApi.png)

Haga click en el boton para activar el acceso al API

![apiEnable](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/apiEnable.png)


Al habilitar el API se crea automáticamente un cliente no interactivo `auth0-authz` que utilizaremos para las llamadas a esta extensión.
Para que el cliente no `auth0-authz` sea visible a la extensión debemos cambiarle el tipo de cliente para esto dirijase a `Clients` en el dashboard. Haga click en el cliente y edite el tipo para que sea `Regular WebApplication` 

![webapp](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/webapp.png)

a continuación podrá asociar el cliente a la extensión

![role](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/role.png)

## Crear permisos

### Reglas para nombrar permisos

* Los permisos se deben nombrar primero el método y luego el recurso separado por dos puntos sin espacios, deben ser en minúscula `read:artists`
* El permiso debe nombrarse igual al recurso que haya creado, como por ejemplo para el recurso `/users` debe utilizar en el permiso `users` ... `delete:users`
* Los métodos permitidos para los permisos son `create,read,update,delete` 

## Asociar permisos a roles

Para asociar permisos a los roles  dirijase a la vista de roles y seleccione la opción editar (lápiz pequeño en la tabla), podrá ver todos los permisos que ha creado. Puede activar los que desee para el rol actual haciendo clic sobre ellos.

![asociarPermisos](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/asociarPermisos.png)

## Archivos de configuración  y credenciales 

La información que la aplicación necesita para funcionar correctamente con los servicios de autenticación se encuentra en el archivo `auth0.properties`

![properties](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/auth0.png)

### Propiedades

Como se puede observar en la imagen anterior `https://alejandr0.auth0.com/` esta en las llamadas a los enpoints. 
Para saber cual es el dominio de su cuenta dirijase al `dashboard` y haga click en el cliente no interactivo que usted creó en los pasos anteriores.

![credentialsNoi](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/credentialsNoI.png)

Copie el **client id** y **client secret** y péguelos en **authenticationClientId** y **authenticationClientSecret** del archivo `auth0.properties`

Regrese a `Clients` y haga clic en la aplicación `auth0-authz` (REGULAR WEB APPLICATION), copie el **client id** y **client secret** y péguelos en **clientId** y **secretKey** del archivo `auth0.properties`

Por último entre a la extensión de autorización y copie la url de la extensión y péguela en el campo `authorizationExtension` del archivo `auth0.properties`
**recuerde copiar el nombre del grupo también**

![urlExtension](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/urlExtension.png)

## Autorizar clientes para la extensión y managementApi

Compruebe que el los dos clientes no interactivos tienen autorización para acceder a la extensión. Seleccione Apis en el dashboard y a continuación haga clic en `auth0-authorization-extension-api` y elija la pestaña `non interactive clients` verifique que los clientes que se conectan a la extensión están autorizados.

![authApi](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/authoApi.png)

haciendo click en el `chevron` que se encuentra al lado del botón authorize podrá ver los scopes seleccione todos y guarde los cambios

![scopes](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/scopes.png)

repita este paso para managementApi 

## Configurar la conexión a base de datos para la cuenta auth0

Dirijase a `Account Settings` y ubique `default Directory` agrege `Username-Password-Authentication`

 ![conexion](https://github.com/alejandroquintero/auth0_artwork/blob/master/images/conexion.png)

## Consideraciones

Al hacer cambios en los roles o permisos debe volver a hacer clean and build en su aplicación  para refrescar el cache





















































