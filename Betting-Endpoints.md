# Betting Endpoints


**Spread and O/U odds with winner**:  
[sports.core.api.espn.com/v2/sports/football/leagues/nfl/teams/**:TEAM_ID**/odds/1002/past-performances?limit=200][1]

<details><summary>Example item</summary>

> ```json
> "spread": 4.5,
> "overOdds": -106,
> "underOdds": -104,
> "lineDate": "2012-09-09T17:00Z",
> "totalLine": 48,
> "totalResult": "U",
> "moneyLineOdds": 200,
> "moneylineWinner": false,
> "spreadOdds": -104,
> "spreadWinner": false
> ```
</details>

**Game outcome predictor**:    
[sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/**:EVENT_ID**/competitions/**:EVENT_ID**/odds/1003/predictors][2]

**ML history**:  
[sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/**:EVENT_ID**/competitions/**:EVENT_ID**/odds/1002/history/**0**/movement?limit=100][3]

**Spread history**:  
[sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/**:EVENT_ID**/competitions/**:EVENT_ID**/odds/1002/history/**1**/movement?limit=100][4]

**Win probability after each play**:  
[sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/**:EVENT_ID**/competitions/**:EVENT_ID**/probabilities?limit=300][5]

**Over/Under history (last 5 games)**:  
[sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/**:EVENT_ID**/competitions/**:EVENT_ID**/odds/1002/head-to-heads][6]


[1]: https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/teams/10/odds/1002/past-performances?limit=200

[2]: https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1003/predictors

[3]: https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002/history/0/movement?limit=100

[4]: https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002/history/1/movement?limit=100

[5]: https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/probabilities?limit=300

[6]: https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002/head-to-heads


<!--
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/competitors/10/odds/1003/similarities
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/competitors/23/odds/1003/similarities
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1001
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002/head-to-heads
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002/history/0
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002/history/1
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002/history/2
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1002
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1003/head-to-heads
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1003/predictors
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401249063/competitions/401249063/odds/1003
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2020/teams/10
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/seasons/2020/teams/23
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/teams/10/odds/1002/past-performances
http://sports.core.api.espn.com/v2/sports/football/leagues/nfl/teams/23/odds/1002/past-performances
-->
