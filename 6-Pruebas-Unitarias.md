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

![image](https://user-images.githubusercontent.com/49702007/179447371-a5d4d40f-0e3e-4ffe-adbf-d204f423254f.png)

## moq
En esta carpeta se crearán todos lo moq necesarios para las pruebas unitarias

## feature
En esta carpeta se creará todos las pruebas unitarias con una estructura similar a los feature de la capa aplication