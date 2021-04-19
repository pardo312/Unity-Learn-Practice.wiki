# 🌞 Introduction 🌞

The factory pattern is a pattern that handle the instatiation of our objects in one single place(class). This help us by not having the instantiations spread all over our scripts, not knowing where a certain object is instantiated.

# 🔨 How it works? 🔨

In unity/c# we can implement the factory pattern by having a factory that will instantiate a certain implementation of an abstract class that we choose, something like this:

<p align="center">
<img width="50%" src="https://i.imgur.com/5JaKhx0.png">
</p>

# 🌀 Example 🌀

In our example we will examine an ability system, so it will look something like this:

<p align="center">
<img width="50%" src="https://i.imgur.com/ayIAXPU.png">
</p>

The ability factory will have a constructor that will search for every Ability in our assembly and then create a dictionary pointing the name(i.e fire) with the type (FireAbility.cs). 

<pre><code>public AbilityFactory(){
    var abilityTypes = Assembly.GetAssembly(typeof(Ability)).GetTypes().Where(myType => !myType.IsAbstract && myType.IsSubclassOf(typeof(Ability)));

    abilitiesByName = new Dictionary<string, Type>();

    foreach (var type in abilityTypes)
    {
        var tempEffect = Activator.CreateInstance(type) as Ability;
        abilitiesByName.Add(tempEffect.Name, type);
    }
}</code></pre>

Then when we want to search for a certain class to instantiate all we do is as the dictionary and if it exist, we instantiated:

<pre><code>public AbilityFactory(){
    var abilityTypes = Assembly.GetAssembly(typeof(Ability)).GetTypes().Where(myType => !myType.IsAbstract && myType.IsSubclassOf(typeof(Ability)));

    abilitiesByName = new Dictionary<string, Type>();

    foreach (var type in abilityTypes)
    {
        var tempEffect = Activator.CreateInstance(type) as Ability;
        abilitiesByName.Add(tempEffect.Name, type);
    }
}</code></pre>

The benefit of having all of this objects descend from an abstract class is that when we isntantiate them, we can assing a Proccess method, that will execute for each class. For example: 

<pre><code>public class FireAbility : Ability
{
    public override string Name => "Fire";

    public override void Process() {
        Debug.Log("Fire Creation");
    }
}</code></pre>
