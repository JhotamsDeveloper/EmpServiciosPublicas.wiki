Esta capa sera la responsable de la seguridad de la plataforma la cual tendrá las siguientes funcionalidades.
- Crear nuevos usuarios
- Login de usuarios
- Mantener la session de usuario

## Aplication
> Creación de modelos y interfaces requeridas para la seguridad de la plataforma
>
> ![image](https://user-images.githubusercontent.com/49702007/178895670-0620f53c-05d2-46db-93a0-0e2b3a52f313.png)
>
> Estas clases son genéricas y se pueden utilizar en cualquier proyecto, acceder a ellas desde [aqui](xxxxx)

## Infraestructure
>Se crear un nuevo proyecto de libreria llamado **EmpServiciosPublicas.Infrastructure.Identity**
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
