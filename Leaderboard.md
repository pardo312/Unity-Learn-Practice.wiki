We are going to take a look at the leaderboard functionality of playfab. This leaderboard only works with the playfab statistics, it doesn't work with the player data.

# ⏬Get Leaderboard⏬

Like the previous parts of the wiki, we will create a request for the leaderboard and then we assign an onSuccess and an Onfailure callback:

<pre><code>    public void GetLeaderBoard(){
        var requestLeaderboard = new GetLeaderboardRequest{StartPosition = 0, StatisticName = "MaxScore", MaxResultsCount = 20};
        PlayFabClientAPI.GetLeaderboard(requestLeaderboard,OnSuccessGetLeaderboard,OnFailureGetLeaderboard);
    }

    void OnSuccessGetLeaderboard(GetLeaderboardResult result){

        foreach (PlayerLeaderboardEntry player in result.Leaderboard)
        {
            Debug.Log(player.DisplayName + ": " + player.StatValue);
        }
    }

    void OnFailureGetLeaderboard(PlayFabError error){
        Debug.LogError(error.GenerateErrorReport());
    }</code></pre>