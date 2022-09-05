Esta capa sera la responsable de la implementación del ORM que en este caso es EntityFrameworkCore

Paquetes nuget que son requerido en esta capa.
- EntityFrameworkCore
- Microsoft.Extensions.Logging.Abstractions
- Microsoft.Extensions.Hosting
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.Extensions.Options.ConfigurationExtensions
- SendGrid

![image](https://user-images.githubusercontent.com/49702007/179386450-5b9263b3-932c-4518-9bad-687af731d8c8.png)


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
>Para ejecutar migraciones en el proyecto debes primero seleccionar la api como proyecto de inicio y en el package manager console debes de seleccionar el proyecto de infrastructure como se muestra a continuación
>
>![image](https://user-images.githubusercontent.com/49702007/178652620-8111cc8a-187b-4d3d-be50-3b2e07f26984.png)
>
> ## Comando a ejecutar
> - add-migration -contex EmpServiciosPublicosDbContext: Este scripts inicializa la migración.
> - update-database -context EmpServiciosPublicosDbContext: Este scripts actualiza la base de datos de acuerdo con el scritps generado en el init
>
> En muchas ocasiones es necesario crear un script en donde se genere la actualización de otras bases de datos como pre-producción y producción, el siguiente scripts te facilita esta operabilidad.
> - Script-Migration -From [V0-0-1] -To [V0-0-2]: Donde [V0-0-1] es 20220713045747_V0-0-1 (se omite los números y el guión bajo), es recomendable tener más de una migración.

 





_En esta capa se implementará el ORM que en este caso es EntityFrameworkCore, en caso de que se desea cambiar de ORM solo esta capa se vera afectada._

