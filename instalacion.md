## Instalando Structure
Para llevar a cabo la instalación de **Structure** es necesario realizar los siguientes pasos.

## Paso 1 - Descargando el proyecto
Para descargar el proyecto se debe ejecutar el comando `git clone https://github.com/franciscomasi/structure.git` esto generará un directorio structure con todo el contenido del proyecto.

## Paso 2 - Configurando parameters.yml
Se debe configurar el archivo _parameters.yml_ con los parámetros que utilice su configuración de ambiente. Para ello diríjase a _app/config_ y edite el archivo _parameters.yml_.

Ejemplo:

```yml
parameters:
    database_host: 127.0.0.1
    database_port: null
    database_name: web
    database_user: root
    database_password: null
    mailer_transport: smtp
    mailer_host: 127.0.0.1
    mailer_user: yourapp@yourapp.com
    mailer_password: 'Demo String'
    secret: ThisTokenIsNotSoSecretChangeIt
```
## Paso 3 - Actualizar las dependencias del backend
Para actualizar las dependencias del backend se debe ejecutar el siguiente comando `composer install` desde la raíz del proyecto.

## Paso 4 - Creando la base de datos
Para crear la base de datos se debe ejecutar el comando `php bin/console doctrine:database:create`.
> Tener en cuenta que se utilizará el nombre de base de datos indicada en el archivo _parameters.yml_.
Luego de creada la base de datos se debe actualizar la misma con el comando `php bin/console doctrine:schema:update --force`

## Paso 5 - Creando el usuario admin
Para generar el usuario super administrador se debe ejecutar el comando `php bin/console fos:user:create admin admin@admin.com admin --super-admin`
Esto genera un usuario con los siguientes datos:
  * Usuario: admin
  * Clave: admin
  * Email: admin@admin.com
  * Rol: super admin

## Paso 6 - Actualizando las dependencias del frontend
Para actualizar las dependencias del frontend se debe ejecutar el siguiente comando `bower install`
> Tener en cuenta que bower utiliza componentes de git por lo que, si se ejecuta en una consola básica como cmd de windows, se recomienda ejecutarlo desde la consola de git para evitar errores.