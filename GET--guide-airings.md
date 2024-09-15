Information about schedules for recordings.

# http://_tablo_:8885/guide/airings

Provides a list of scheduled airings to be record. This is the list of scheduled recordings that haven't started yet.

```json
[
   "/guide/programs/airings/2005003",
   "/guide/programs/airings/2905945"
]
```

# GET /guide/programs/airings/2905945

Get details about a specific airing to be recorded.

```json
{
   "path":"/guide/programs/airings/2905945",
   "object_id":2905945,
   "program_path":"/guide/programs/2905944",
   "airing_details":{
      "datetime":"2030-01-01T04:59Z",
      "duration":3660,
      "channel_path":"/guide/channels/357025",
      "channel":{
         "object_id":357025,
         "path":"/guide/channels/357025",
         "channel":{
            "call_sign":"CITY",
            "call_sign_src":"CITY",
            "major":57,
            "minor":1,
            "network":"CITYDT",
            "resolution":"hd_1080",
            "favourite":false,
            "tms_station_id":"34200",
            "tms_affiliate_id":"34200",
            "source":"ota"
         }
      },
      "show_title":"2030 New Year's Special"
   },
   "schedule":{
      "state":"scheduled",
      "qualifier":"show",
      "skip_reason":"none",
      "offsets":{
         "start":0,
         "end":0,
         "source":"none"
      }
   }
}
```

# Series, Movies, and Sports

>GET http://_TABLO-IP_:8885/guide/airings

* "series", "movies", "sports" all require a guide subscription
* "programs" are manually scheduled

```json
[
  "/guide/series/episodes/2271819",
  "/guide/movies/airings/2267295",
  "/guide/sports/events/2265867",
  "/guide/programs/airings/2903095"
]
```