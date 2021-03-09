# 🧑Login🧑

For the user Login PlayFab recommends to use this template to start creating the login of your app:

<pre><code>using Unity.Entities;

using PlayFab;
using PlayFab.ClientModels;
using UnityEngine;

public class PlayFabLogin : MonoBehaviour
{
    public void Start()
    {
        //Note: Setting title Id here can be skipped if you have set the value in Editor Extensions already.
        if (string.IsNullOrEmpty(PlayFabSettings.TitleId)){
            PlayFabSettings.TitleId = "144"; // Here goes your own titleId from PlayFab Game Manager
        }
        var request = new LoginWithCustomIDRequest { CustomId = "GettingStartedGuide", CreateAccount = true};
        PlayFabClientAPI.LoginWithCustomID(request, OnLoginSuccess, OnLoginFailure);
    }

    private void OnLoginSuccess(LoginResult result)
    {
        Debug.Log("Congratulations, you made your first successful API call!");
    }

    private void OnLoginFailure(PlayFabError error)
    {
        Debug.LogWarning("Something went wrong with your first API call.  :(");
        Debug.LogError("Here's some debug information:");
        Debug.LogError(error.GenerateErrorReport());
    }
}</code></pre>

From this code we can extract various parts that will help us undertand better some of the working of this system.

First come this part, in which we initialize the API ID of the player with an unique ID for future request:

<pre><code>var request = new LoginWithCustomIDRequest { CustomId = "GettingStartedGuide", CreateAccount = true};
PlayFabClientAPI.LoginWithCustomID(request, OnLoginSuccess, OnLoginFailure);</code> </pre>

The LoginWithCustomID method take the request and, this is the important part, 2 _**callbacks**_ that will have the logic in each case (failure or success)

One we have set the Initial API of playfab we can access its requests. For example we will initiate with the singUpRequest:

<pre><code>var registerRequest = new RegisterPlayFabUserRequest
{
     Email = userEmail,
     Password = userPassword,
     Username = username
};
PlayFabClientAPI.RegisterPlayFabUser(registerRequest, OnRegisterSuccess, OnRegisterFailure);</code></pre>

In the first parth we set up the necesary attributes that the method neeeds into a RegisterPlayFabUserRequest structure, then we tell the API to register the player with those attributes. Easy right?

Next up the login. Works really similar to the register, take a look:

<pre><code> var request = new LoginWithEmailAddressRequest
{
    Email = userEmail,
    Password = userPassword
};
PlayFabClientAPI.LoginWithEmailAddress(request, OnLoginSuccess, OnLoginFailure);</code></pre>
