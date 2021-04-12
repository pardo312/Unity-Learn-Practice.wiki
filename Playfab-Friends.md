Finally we will implement the Playfab Friends functionality.

We could either, get friends, add friends or remove friends. We usually need either the playerID or our playerDisplayName of the player we are going to add as as friend.

# 🚻Get Friends🚻

If we want to get our friends we will use this method:

<pre><code>public void GetFriends() {
    PlayFabClientAPI.GetFriendsList(new GetFriendsListRequest
    {
        IncludeSteamFriends = false,
        IncludeFacebookFriends = false,
        XboxToken = null
    }, result => {
        _friends = result.Friends;
        DisplayFriends(); 
    }, LogPlayFabError);
}</code></pre>

# ➕Add Friend➕

Now if we want to add a friend, we will set a friendID/displayName and we will use the next method:

<pre><code>public void AddFriend(string friendIdType) {
    if(!Enum.TryParse(friendIdType, out FriendIdType idType))
        return;
    var request = new AddFriendRequest();
    switch (idType) {
        case FriendIdType.PlayFabId:
            request.FriendPlayFabId = friendId;
            break;
        case FriendIdType.Username:
            request.FriendUsername = friendId;
            break;
        case FriendIdType.Email:
            request.FriendEmail = friendId;
            break;
        case FriendIdType.DisplayName:
            request.FriendTitleDisplayName = friendId;
            break;
    }
    // Execute request and update friends when we are done
    PlayFabClientAPI.AddFriend(request, result => {
        Debug.Log("Friend added successfully!");
    }, LogPlayFabError);
}</code></pre>

# ⛔Remove Friend⛔

<pre><code>public void AddFriend(string friendIdType) {
    if(!Enum.TryParse(friendIdType, out FriendIdType idType))
        return;
    var request = new AddFriendRequest();
    switch (idType) {
        case FriendIdType.PlayFabId:
            request.FriendPlayFabId = friendId;
            break;
        case FriendIdType.Username:
            request.FriendUsername = friendId;
            break;
        case FriendIdType.Email:
            request.FriendEmail = friendId;
            break;
        case FriendIdType.DisplayName:
            request.FriendTitleDisplayName = friendId;
            break;
    }
    // Execute request and update friends when we are done
    PlayFabClientAPI.AddFriend(request, result => {
        Debug.Log("Friend added successfully!");
    }, LogPlayFabError);
}</code></pre>
