Clean Architecture es una estrategia para desacoplar los casos de uso de los detalles externos.

Para esta arquitectura podemos tomar los cinco pilares fundamentales de la arquitectura.

## Cinco pilares fundamentales de la arquitectura
1. **La independencia del framework** :
> - Esto significa que la arquitectura está desacoplada de cualquier framework externo.
2. **Altamente estable** :
> - Dentro de esta arquitectura es fácil escribir test unitarios.
3. **La independencia UI (User Interface)**
4. **La independencia de la base de datos**
5. **Característica de externa** :
> - La regla de negocio de la arquitectura está completamente aislada y no conocen sobre el mundo exterior.

![Captura de pantalla 2022-06-14 053555](https://user-images.githubusercontent.com/49702007/178121425-b13b085e-2506-4fe8-8207-0b759444eb1d.png)

## DOMAIN
> - Es la capa interior de la arquitectura
> - No tiene algún conocimiento o dependencia externa
> - Usualmente no usamos dependencia en esta capa
> - En esta capa creamos componentes como entidades que representen el modelo de negocio

## APPLICATION
> - Esta capa es extremadamente importante y es básicamente la capa que actúa como un pegante que une la capa de domain con otras capas de nivel superior.
> - En esta capa se declara las interfaces y clases abstractas que se representan en la capa de infraestructura

## INFRAESTRUCTURA
> - Contiene la implementación de las interfaces declaradas en la capa de Application.
> - Este encapsula lógica para comunicarnos con servicios externos como APIs 

## PRESENTATION
> - Esta capa es el proyecto API

## REFERENCIA DEL PROYECTO
![image](https://user-images.githubusercontent.com/49702007/178121939-f6202a1b-2a5a-4da6-a605-1ad35c85e2f8.png)

## DISEÑOS DE PATRONES
- CQRS (Command Query Resposability Segregation)
- Mediator
- Unit Of Work
- Factory
- Singleton
- Chain Resposability
- Strategy

