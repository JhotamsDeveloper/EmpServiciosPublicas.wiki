Esta capa sera la responsable de la definición e implementación de los casos de uso de negocio que incluye reglas y excepciones en la logica de los procedimientos.

Paquetes nuget que son requerido en esta capa.
- MediatR.Extensions.Microsoft.DependencyInjection
- FluentValidation
- FluentValidation.DependencyInjectionExtensions
- AutoMapper
- AutoMapper.Extensions.Microsoft.DependencyInjection
- Microsoft.Extensions.Logging.Abstractions


![image](https://user-images.githubusercontent.com/49702007/178132647-d45ccaa4-ff10-49a0-a192-b11247be4da8.png)
## Contracts
> En esta carpeta debe contener todos los contractos, es decir, todas aquellas interfaces que representen la abstración de la implementación de los casos de uso.
> Dentro de contracts se crearán las siguientes carpetas
>
> ![image](https://user-images.githubusercontent.com/49702007/178133221-aef2d0a7-b8c8-41ab-bd89-6c781ff1de5a.png)
> - **Persistence**: Esta implementarás interfaces genéricas
>> - **IAsyncRepository**: Métodos genéricos para manipular la información de la base de datos
>> 
## Features
> En esta carpeta se aplicará el patrón de diseño CQRS para manejar los casos de uso

## Behaviours
> En esta carpeta se aplicará todos los comportamientos de acuerdo a los casos de uso