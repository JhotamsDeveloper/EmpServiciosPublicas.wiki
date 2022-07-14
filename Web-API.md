Este es un proyecto web api de .net el cual conectará todos los servicios de la aplicación a través de su propio controller, los controller de cada servicio sera muy similar a este.

Paquetes nuget que son requerido en esta capa.
- Microsoft.EntityFrameworkCore.Tools

![image](https://user-images.githubusercontent.com/49702007/178193987-910b4082-5c5f-4e8b-a03d-1eb521281406.png)

## Configuración de los servicios
A lo largo de este proyecto hemos registrado los servicios en su propia capa pero es necesario registrar esos servicios en el program.cs del api de la siguiente manera.

![image](https://user-images.githubusercontent.com/49702007/178407982-eaeb5944-b03d-40e4-a242-b881d06fef51.png)
