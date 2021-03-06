## Links

- [ECS Assets Folder](https://github.com/pardo312/Unity-Learn-Practice/tree/master/Assets/2.%20ECS%2CJOBS%2CDOTS/Scripts)

## ECS Conecept

ECS is the a new way to work the architecture of your game in Unity. **Instead of** having a monobehaviour script that handles both the logic and the data of the entity(Ex: player) **we will have** the next architecture:

- The **Entity** will be the thing we are going to assign some values and modify.
- The **Component** are the data structures, here we will define the type of values we are going to asign to the player. This data can or not be **_shared_** which means that various entities that have some of the same values of the Component will be stored sequentially in memory in order to load them much faster.
- The **Systems** wich will handle all the logic, applied on a certain component

## Tips and Tricks

- To use ECS you will need to add this package: com.unity.entities
- To use the RenderMesh Component In ECS add this package: com.unity.rendering.hybrid