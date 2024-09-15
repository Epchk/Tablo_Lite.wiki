Posting a properly formatted JSON data structure to the /guide/programs endpoint will create a scheduled recording.

* _body_.config.channel_path = a path returned from /guide/channels
* _body_.config.duration = the number of seconds to record. 
   - 1800 = 30min,
   - 3600 = 1 hour,
   - 5400 = 90 minutes,
   - 7200 = 2 hours,
   - 9000 = 2.5 hours,
   - 10800 = 3 hours
* _body_.config.once = the date and time to start the recording
* _body_.title = the title to give the recording

# http://_tablo_:8885/guide/programs
**Method: POST**
**Body:**
```json
{
   "schedule":{
      "rule":"all",
      "offsets":{"start":0,"end":0,"source":"none"}
   },
   "schedule_rule":"all",
   "config":{
      "title":"test",
      "channel_path":"/guide/channels/NNNNNN",
      "duration":3600,
      "kind":"once",
      "once":{"year":2038,"month":1,"day":19,"hour":3,"minute":14,"timezone":"America/Toronto"}
   },
   "program":{"title":"test"},
   "show_counts":{"airing_count":1,"conflicted_count":0,"scheduled_count":1},
   "keep":{"rule":"none","count":null},
   "recordings_path":null
}
```

//NOTE:// The 2-Tuner Tablo (and probably others) suffer from the "Year 2038" problem and so will not record anything after 3:14AM UTC on January 19, 2038.