Esta capa sera la responsable de la seguridad de la plataforma la cual tendrá las siguientes funcionalidades.
- Crear nuevos usuarios
- Login de usuarios
- Mantener la session de usuario

## Aplication
> Creación de modelos y interfaces requeridas para la seguridad de la plataforma
>
> ![image](https://user-images.githubusercontent.com/49702007/179158267-84b4544e-a167-431a-992c-50726bef0eb8.png)
>
>> - CustomeClaimTypes: Este es una clase estatica para crear constantes que se utilizarán como key en un diccionario para crear los claims
>> - Contracts (Identity): En esta carpeta se crearán todos las interfaces necesaria para el proyecto identity, estas clases es genérica y se pueden utilizar en cualquier proyecto, acceder a ellas desde [aqui](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/blob/master/EmpServiciosPublicas.Aplication/Contracts/Identity/IAuthServices.cs)
>> - Models (Identity): En esta carpeta se crearán todos los modelos necesaria para el proyecto identity, estas clases es genérica y se pueden utilizar en cualquier proyecto, acceder a ellas desde [aqui](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/tree/master/EmpServiciosPublicas.Aplication/Models)
>
> _La propiedad Key del modelo JwtSettings es importante guardarla en un lugar seguro_


## Infraestructure
>Se crea un nuevo proyecto de libreria llamado **EmpServiciosPublicas.Infrastructure.Identity**
>
> Paquetes nuget que son requerido en esta capa.
> - Microsoft.AspNetCore.Authentication.JwtBearer
> - Microsoft.AspNetCore.Identity
> - Microsoft.AspNetCore.Identity.EntityFrameworkCore
> - Microsoft.Extensions.Options.ConfigurationExtensions
> - System.IdentityModel.Tokens.Jwt
> - Microsoft.EntityFrameworkCore.SqlServer
> - Microsoft.EntityFrameworkCore.Tools
>
> Con el proyecto creado referenciamos la capa de aplication para implementar la lógica de las interfaces de identity
> 
> ![image](https://user-images.githubusercontent.com/49702007/178902230-04c74f52-87fa-47cf-b8ef-b7c9894c9347.png)
>
> ## Carpetas del proyecto
>
> ![image](https://user-images.githubusercontent.com/49702007/179342142-4708af44-89dc-4ae8-8e98-6fcc250fea28.png)
>
> ### Configuración
> En esta carpeta se creará toda aquella data base que requiere la aplicación para inicializar que desde lógica podemos dar aprovechando los modelos de identity
>
>
> ### Migración
>Para crear la migración de las clases a la base de datos es importante tener una base de datos con el mismo nombre de la cadena de conexión que hemos establecido en el appsettings, en mi caso es IdentityEmpServiciosPublicosS1
>
>
>Para ejecutar migraciones en el proyecto debes primero seleccionar la api como proyecto de inicio y en el package manager console debes de seleccionar el proyecto de seguridad como se muestra a continuación
>
>![image](https://user-images.githubusercontent.com/49702007/179165878-0557f0ea-529c-430c-99bc-856013332e28.png)
>
>Una vez tengas el proyecto listo, ejecuta la siguiente linea de comonado en el package manager console
>
> - `add-migration GenerateTables -context EmpServiciosPublicasIdentityDbContext`: Para generar el scripts que se ejecutará en la base de datos
> - `Update-Database -context EmpServiciosPublicasIdentityDbContext`: Para ejecutar y crear las tablas en la base de datos
> En muchas ocasiones es necesario crear un script en donde se genere la actualización de otras bases de datos como pre-producción y producción, el siguiente scripts te facilita esta operabilidad.
>
> - `Script-Migration -From [V0-0-1] -To [V0-0-2] -context EmpServiciosPublicasIdentityDbContext`: Donde [V0-0-1] es 20220713045747_V0-0-1 (se omite los números y el guión bajo), es recomendable tener más de una migración.
>
> _**NOTA**: Ajusta el -context de acuerdo al nombre que tiene tu dbContex_
>
> ## Models
>
> En esta carpeta se creará los modelos que podemos agregarle al EntityFrameworkCore
>
> ## Services
>
> En esta carpeta se creará la lógica de las firmas de las interfaces que se encuentra en al capa de aplication
>
> ## EmpServiciosPublicasIdentityDbContext
>
> En este archivo es el contex de EntityFrameworkCore
>
> ## IdentityServiceRegistration
>
> En este archivo es donde se registran todos los servicios de los paquetes nuget que se instalaron en este proyecto











Esta capa identity es genérica y se pueden utilizar en cualquier proyecto, acceder a ellas desde [aqui](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/tree/master/EmpServiciosPublicas.Infrastructure.Identity)
