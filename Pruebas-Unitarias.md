Esta capa sera el responsable de la implementación de las pruebas unitarias Unit Test

Paquetes nuget que son requerido en esta capa.
- xunit
- xunit.runner.visualstudio
- Microsoft.NET.Test.Sdk
- Moq
- AutoFixture
- Shouldly
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.InMemory

Con el proyecto creado referenciamos la capa de aplication y infrastructure
![image](https://user-images.githubusercontent.com/49702007/179429073-b1055e0e-e6da-43ca-a675-5f5ef4b155e2.png)

Estas pruebas unitarias va a testear la capa aplication por ende va a tener una escructura muy similar a la capa aplication.