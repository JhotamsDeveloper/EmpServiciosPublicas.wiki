Esta capa sera la responsable de la definición e implementación de los casos de uso de negocio que incluye reglas y excepciones en la logica de los procedimientos.

Paquetes nuget que son requerido en esta capa.
- MediatR.Extensions.Microsoft.DependencyInjection
- FluentValidation
- FluentValidation.DependencyInjectionExtensions
- AutoMapper
- AutoMapper.Extensions.Microsoft.DependencyInjection
- Microsoft.Extensions.Logging.Abstractions
- Microsoft.AspNetCore.Http
- Microsoft.Extensions.Configuration.Abstractions
- Microsoft.Extensions.Options.ConfigurationExtensions

![image](https://user-images.githubusercontent.com/49702007/178186934-0f0dc777-76ce-4e5d-b8e8-7cc946d90565.png)

## Contracts
> En esta carpeta debe contener todos los contractos, es decir, todas aquellas interfaces que representen la abstración de la implementación de los casos de uso.
> Dentro de contracts se crearán las siguientes carpetas
>
>
> ### Persistence
> Esta implementarás las interfaces genéricas
>> - **IAsyncRepository**: Interfaz con firmas genéricas para manipular la información de la base de datos
>> - **IPostRepository**: Interfaz con firmas personalizada para los post
>
> En caso de que se requiera crear métodos personalizado al proyecto se crea de la siguiente manera
>
> `public interface IPostRepository: IAsyncRepository<Post>`
>
> ![image](https://user-images.githubusercontent.com/49702007/178133821-ed37c777-2508-4618-8615-a5bb7ba354fc.png)
>
> ### Infrastructure
> Esta implementará las interfaces de los servicios externos que tendra la API como por ejemplo 
>
>`public interface IEmailService`

## Features
> En esta carpeta se aplicará el patrón de diseño CQRS para manejar los casos de uso, la infraestructura de esta carpeta es la siguiente.
>> - Carpeta a la que se le va a realizar los casos de usos, esta carpeta contiene dos subcarpetas
>>> - **Commands**: Implementaciones para escricturas de datos, estas a su vez tendrán carpetas con los nombres de los procedimientos
>>>> - NameFileCommand: Son las propiedades que se envia a nivel del request la creación de los casos de uso (lógica del producto)
>>>> - NameFileCommandHandler: Lógica del producto
>>>> - NameFileCommandValidator: Son las validaciones de cada una de las propiedades del nameFileCommand a través de FluentValidation
>>> - **Queries**: Implementaciones para lectura de datos, estas a su vez tendrán carpetas con los nombres de los procedimientos
>>>> - NameFileCommand: Son las propiedades que se envia a nivel del request la creación de los casos de uso (lógica del producto)
>>>> - NameFileCommandHandler: Lógica del producto
>>>> - NameFileMv: Es el model view que retornará el query
>>
> ![image](https://user-images.githubusercontent.com/49702007/178167564-29983aaa-e0c3-4c56-a95d-77925ae84214.png)


## Behaviours
> En esta carpeta se aplicará todos los comportamientos en tiempo pipeline (antes de llegar a la lógica) de acuerdo a los casos de uso, este tendrá dos archivos.
> - **[UnhandledExceptionBehaviour](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/blob/master/EmpServiciosPublicas.Aplication/Behaviours/UnhandledExceptionBehaviour.cs)**: Es una configuración que sirve para cualquier proyecto, su función es obtener los posibles errores que se puedan generar en la lógica del producto.
>
> - **[ValidationBehaviour](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/blob/master/EmpServiciosPublicas.Aplication/Behaviours/ValidationBehaviour.cs)**: Es una configuración que sirve para cualquier proyecto, su función es obtener las validaciones que se rompieron en fluentValidation.
>
## Exceptions
> Esta carpeta tendrá todas las excepciones de negocio que tendrá la librería aplication
> - **[NotFoundException](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/blob/master/EmpServiciosPublicas.Aplication/Exceptions/NotFoundException.cs)**: Es una configuración que sirve para cualquier proyecto, su función es obtener los posibles errores que se puedan generar en la lógica del producto.
>
> - **[ValidationException](https://github.com/JhotamsDeveloper/EmpServiciosPublicas/blob/master/EmpServiciosPublicas.Aplication/Exceptions/ValidationException.cs)**: Es una configuración que sirve para cualquier proyecto, su función es obtener las excepciones de las validaciones que se rompieron en fluentValidation.

## Models
> Esta carpeta tendrá todos los modelos que se requeren para esta libreria

## Mappings
> Esta carpeta tendrá la configuración de la libreria de Automapper con las entidades que conecta con las bases de datos

## ApplicationServiceRegistration
> Este archivo sera el encargado de registrar todos los servicios de los paquetes nuget.