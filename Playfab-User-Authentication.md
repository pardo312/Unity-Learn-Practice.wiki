One we have set the Initial API of playfab we can access its requests. For example we will initiate with the singUpRequest...

# 🆕Singup🆕

<pre><code>var registerRequest = new RegisterPlayFabUserRequest
{
     Email = userEmail,
     Password = userPassword,
     Username = username
};
PlayFabClientAPI.RegisterPlayFabUser(registerRequest, OnRegisterSuccess, OnRegisterFailure);</code></pre>

In the first parth we set up the necesary attributes that the method neeeds into a RegisterPlayFabUserRequest structure, then we tell the API to register the player with those attributes. Easy right?


Next up the login.

# ✅Login✅

Works really similar to the register, take a look...

<pre><code> var request = new LoginWithEmailAddressRequest
{
    Email = userEmail,
    Password = userPassword
};
PlayFabClientAPI.LoginWithEmailAddress(request, OnLoginSuccess, OnLoginFailure);</code></pre>

# ♻RequestResponse Callback♻

If you can see, in both singup and login we pass the respective OnRequestSuccess and OnRequestFailure, This methods will usually have the logic to show a message to the player in each case. Also can contains some logic like storing the email and password in a PlayerPref in order to remember that the user is alredy login when he restarts or comes back the app. Something like this: 

<pre><code>private void OnRegisterSuccess(RegisterPlayFabUserResult result)
{
    Debug.Log("Congratulations, you made your first successful registe!");
    PlayerPrefs.SetString("EMAIL", userEmail);
    PlayerPrefs.SetString("PASSWORD", userPassword);
    loginPanel.SetActive(false);
    logoutButton.SetActive(true);
}</code></pre>