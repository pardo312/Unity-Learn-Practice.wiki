# 📑Creation of Component📑

A component is a data structure that inherits from **_IComponentData_**, there is no more science to it 😁. Here is an example

<pre><code>using Unity.Entities;

public struct ExampleComponent : IComponentData
{
    public int number;
}
</code></pre>

# 🧑Creation of Entity🧑

To create an Entity we will need an **_EntityManger_**. In order to create this EntityManager we will create a class that inherits from monobehaviour, in this class we only use the Start method(regarding the monobehaviour methods, you can make more classes to preserve the clean code).

In the start method, we will create an entity manager like this.

<pre><code>EntityManager entityManager = World.DefaultGameObjectInjectionWorld.EntityManager;
</code></pre>

This entity manager will handle a lot of things in our entity, such as creation of entities or setting components to these entities.

In order to create a bunch of entities that will share the same components we will create an entity architecture. Like this:

<pre><code>EntityArchetype entityArchetype = entityManager.CreateArchetype(
            typeof(ComponentName)
);
</code></pre>

Then we will take this architecture and we will create a bunch of entities that will share this components.

<pre><code>NativeArray<Entity> entityArray = new NativeArray<Entity>(numberOfPlayersToSpawn, Allocator.Temp);
entityManager.CreateEntity(entityArchetype, entityArray);
</code></pre>

# ⚙Creation of System⚙

A system will handle all the logic that we are going to apply to the components. So for each entity we are going to that the reference of a certain component a modify it the way we want. In this example we are modifying the level of the player, so we take the LevelComponent reference and we add 1 to his level attribute every frame.

<pre><code>public class LevelUpSystem : ComponentSystem
{
    protected override void OnUpdate(){
        Entities.ForEach((ref LevelComponent levelComponent) =>{
            levelComponent.level += 1f * Time.DeltaTime;
        });
    }
}</code></pre>