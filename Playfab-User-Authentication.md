One we have set the Initial API of playfab we can access its requests. For example we will initiate with the singUpRequest...

# Singup

<pre><code>var registerRequest = new RegisterPlayFabUserRequest
{
     Email = userEmail,
     Password = userPassword,
     Username = username
};
PlayFabClientAPI.RegisterPlayFabUser(registerRequest, OnRegisterSuccess, OnRegisterFailure);</code></pre>

In the first parth we set up the necesary attributes that the method neeeds into a RegisterPlayFabUserRequest structure, then we tell the API to register the player with those attributes. Easy right?


Next up the login.

# Login

Works really similar to the register, take a look...

<pre><code> var request = new LoginWithEmailAddressRequest
{
    Email = userEmail,
    Password = userPassword
};
PlayFabClientAPI.LoginWithEmailAddress(request, OnLoginSuccess, OnLoginFailure);</code></pre>
