## Get rushing/passing stats for athlete games

```sh
curl -o 14876.json 'https://site.web.api.espn.com/apis/common/v3/sports/football/nfl/athletes/14876/overview' 

jq '.gameLog.statistics 
| map( 
  .displayName as $dn
  | .labels as $cols 
  | .events 
  | map(.eventId as $event 
    | .stats as $row 
    | $cols 
    | {type: $dn, event: $event} + with_entries({"key": .value, "value": $row[.key]})
  )
) | flatten | group_by(.event) 
| map({"\(.[0].event)":  map(del(.event))})' 14876.json
```