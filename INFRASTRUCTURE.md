Esta capa sera la responsable de la implementación del ORM que en este caso es EntityFrameworkCore

Paquetes nuget que son requerido en esta capa.
- EntityFrameworkCore
- Microsoft.Extensions.Logging.Abstractions
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.Extensions.Configuration
- Microsoft.EntityFrameworkCore.Tools
- SendGrid

![image](https://user-images.githubusercontent.com/49702007/178407562-26b090fd-a6bd-4a19-9bca-6a379370a516.png)


## Persistence
> En esta carpeta implementará _context de entityFrameworkCore y tendrá un archivo para crear data de manera automatica.
>
> - **EmpServiciosPublicosDbContext**: Este archivo es el encargado de inicializar y crear las migraciones de entityFrameworkCore
> - **EmpServiciosPublicosDbContextSeed**: Este archivo es el encargado de configurar data al iniciar la aplicación

## Repositories
> En esta carpeta se implementará todas las lógicas genéricas y personalizadas de las interfaces de **EmpServiciosPublicas.Aplication.Contracts** 
> - **[RepositoryBase](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/blob/master/EmpServiciosPublicas.Infrastructure/Repositories/RepositoryBase.cs)**: Es una configuración que sirve para cualquier proyecto, en esta se encuentra la lógica de todas las firmas genéricas.

## Email
> En carpeta encontrará la lógica de la firma EmailService.

## InfrastructureServiceRegistration
> Este archivo sera el encargado de registrar todos los servicios de los paquetes nuget.


# Migraciones

_En esta capa se implementará el ORM que en este caso es EntityFrameworkCore, en caso de que se desea cambiar de ORM solo esta capa se vera afectada._

