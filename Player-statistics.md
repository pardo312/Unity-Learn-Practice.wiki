Up next, we will see the player statistics. This one is pretty simple, there are 2 methods, one for posting the stats and one for getting the stats.

# ⏫Posting Stats⏫⏬
For posting stats we will use the next method:

<pre><code>public void UploadStats() {
    PlayFabClientAPI.UpdatePlayerStatistics(new UpdatePlayerStatisticsRequest
    {
        // request.Statistics is a list, so multiple StatisticUpdate objects can be defined if required.
        Statistics = new List<StatisticUpdate> {
            new StatisticUpdate { StatisticName = "PlayerHealth", Value = playerHealth },
            new StatisticUpdate { StatisticName = "PlayerLevel", Value = playerLevel },
            new StatisticUpdate { StatisticName = "MaxScore", Value = maxScore },
        }
    },
    result => { Debug.Log("User statistics updated"); },
    error => { Debug.LogError(error.GenerateErrorReport()); });
}</code></pre>

Remember that in order to use this method you will hace to activate the next settings in the playfab dashboard:

<p align="center">
<img width="30%" src="https://i.imgur.com/HnyMgwq.png">
</p>

<p align="center">
<img width="70%" src="https://i.imgur.com/BfCqx1x.png">
</p>

# ⏬Getting Stats⏬

For gettin stats we will use the next methods:

<pre><code>public void GetStats() {
    PlayFabClientAPI.GetPlayerStatistics(
        new GetPlayerStatisticsRequest(),
        OnGetStatistics,
        error => Debug.LogError(error.GenerateErrorReport())
    );
}</code></pre>

<pre><code>public void OnGetStatistics(GetPlayerStatisticsResult result) {
    Debug.Log("Received the following Statistics:" + result.Statistics.Count);
    foreach (var eachStat in result.Statistics){
        Debug.Log("Statistic (" + eachStat.StatisticName + "): " + eachStat.Value);
        switch(eachStat.StatisticName){
            case "PlayerHealth":
                playerHealth = eachStat.Value;
                Debug.Log("PlayerHealth: "+playerHealth);
                break;
            case "PlayerLevel":
                playerLevel = eachStat.Value;
                Debug.Log("PlayerLevel: "+playerLevel);
                break;
            case "MaxScore":
                maxScore = eachStat.Value;
                Debug.Log("MaxScore: "+maxScore);
                break;
        }
    }
}</code></pre>