Este es un proyecto web api de .net el cual conectará todos los servicios de la aplicación a través de su propio controller, los controller de cada servicio sera muy similar a este.

Paquetes nuget que son requerido en esta capa.
- Microsoft.EntityFrameworkCore.Tools

![image](https://user-images.githubusercontent.com/49702007/178193987-910b4082-5c5f-4e8b-a03d-1eb521281406.png)

## Configuración de los servicios
A lo largo de este proyecto hemos registrado los servicios en su propia capa pero es necesario registrar esos servicios en el program.cs del api de la siguiente manera.

![image](https://user-images.githubusercontent.com/49702007/178407982-eaeb5944-b03d-40e4-a242-b881d06fef51.png)

Si desea agregar el proyecto de seguridad debes de registrar sus servicios y decirle a la web api que va a utilizar el authentication

![image](https://user-images.githubusercontent.com/49702007/179162919-6f21e824-a440-4274-a4b1-d9f0442e8f0e.png)

## Configuración de los CORS
Los cors con una políticas que se debe de agregar a los proyectos a las api's .net para que sean consumidas con frameword de javascripts

![image](https://user-images.githubusercontent.com/49702007/179163899-395961bc-fc61-4e25-9374-661125e607c1.png)

## Authorization
En los controller puedes darle roles de autorizaciones de acuerdo a los roles que hayas implementado en la capa de seguridad, los roles de ponen de la siguiente forma.
```
   [HttpGet("{typePqrsd}", Name = "GetByType")]
   [Authorize(Roles = "Administrator")]
   [ProducesResponseType(typeof(IEnumerable<PqrsdMv>), (int)HttpStatusCode.OK)]
   public async Task<ActionResult<IEnumerable<PqrsdMv>>> GetPqrsdByTypePqrsd(string typePqrsd)
```
A este endpoind llamado **GetByType** lo estamos restringiendo a que solo los administradores pueder ejecutar el servicio

## Soportar archivos en storage
Para esta aplicación es necesario guardar archivos .pdf y archivos con extension de imagenes, por ende se debe de habilitar UseStaticFiles en el program.cs

![image](https://user-images.githubusercontent.com/49702007/187372902-d6d91109-aeef-45dd-910e-57c7076ea05d.png)
