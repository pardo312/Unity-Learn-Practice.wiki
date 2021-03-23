# 1️⃣Delegate1️⃣

Delegate are attributes that consist of a method "template" that we can add methods to it, even from other classes and that when the delegate is executed, all the other methods will too

They are instatiated like this:

<pre><code>public delegate void PlayerDeathDelegate();
public PlayerDeathDelegate playerDeathDelegate;

public void playerDeathDelegateTest() {
    if (playerDeathDelegate != null)
        playerDeathDelegate();
}
</code></pre>

And the other classes can add methods like this:

<pre><code>private void Start() {
    playerLogic = Object.FindObjectOfType<PlayerLogic>();
    playerLogic.playerDeathDelegate += updateUI;
}
private void updateUI() {
    playerScoreText.text = ((int)playerLogic.playerScore).ToString();
    playerKillCountText.text = ((int)playerLogic.playerKillCount).ToString();
}</code></pre>

# 2️⃣Event2️⃣
The events are a property assign to a delegate that will restrict the calling class to only add a method callback. It only will allow to add (+=) a new method callback and will not allow to set (=) the delegate It will not allow the calling class to activate the method. **I.E: PlayerLogic.playerDeathdelegate();**

<pre><code>public delegate void PlayerDeathEventDelegate();
public event PlayerDeathDelegate playerDeathEventDelegate;

public void playerDeathEventDelegateTest() {
    if (playerDeathDelegate != null)
        playerDeathDelegate();
}
</code></pre>

# 3️⃣Action3️⃣
Action is an abreviation of the whole delegate and event attributes. Is used when you want a delegate that has void return type. If you want the funcion to has parameters you can put them inside the <> **I.E: Action<int,string>**


<pre><code>public event Action<int> playerDeathAction;

public void playerDeathActionTest() {
    if (playerDeathAction != null)
        playerDeathAction(4);
}
</code></pre>

# 4️⃣Func4️⃣

Func is an abreviation of the whole delegate and event attributes. Is used when you want a delegate that has a custom return type. The first paramenter of the Func will be its return tipe **I.E: Func<int> returns an int**. If you want the funcion to has parameters you can put them inside the <> before the return parameter **I.E: Func<int,string> the Func return a string an has an int as parameter**


<pre><code>public void playerDeathFuncTest() {
    if (playerDeathFunc != null)
        playerDeathFunc("Hello");
}
</code></pre>
