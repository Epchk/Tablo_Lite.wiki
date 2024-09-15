Returns information about the completed recordings.

# http://_tablo_:8885/recordings/programs/airings

Returns a list of paths to the details for each recording.

```json
[
   "/recordings/programs/airings/2908281",
   "/recordings/programs/airings/2905954",
   "/recordings/programs/airings/45850",
   "/recordings/programs/airings/45846"
]
```

# http://_tablo_:8885/recordings/programs/airings/45850

Probing a specific path from the list returns details about a specific recording.
```json
{
   "path":"/recordings/programs/airings/45850",
   "object_id":45850,
   "program_path":"/recordings/programs/45851",
   "snapshot_image":{
      "image_id":45869,
      "has_title":false
   },
   "airing_details":{
      "datetime":"2017-02-05T19:30Z",
      "duration":8100,
      "channel_path":"/recordings/channels/28554",
      "channel":{
         "object_id":28554,
         "path":"/recordings/channels/28554",
         "channel":{
            "call_sign":"CometTV",
            "call_sign_src":"CometTV",
            "major":49,
            "minor":3,
            "network":"COMET",
            "resolution":"sd",
            "favourite":false,
            "tms_station_id":"97216",
            "tms_affiliate_id":"97051",
            "source":"ota"
         }
      },
      "show_title":"MST3K-Eegah"
   },
   "video_details":{
      "state":"finished",
      "clean":true,
      "cloud":false,
      "uploading":false,
      "audio":"aac",
      "size":1761275904,
      "duration":8120,
      "width":704,
      "height":480,
      "has_snap_grid":true,
      "schedule_offsets":{"start":-15,"end":7,"deprecated":true},
      "recorded_offsets":{"start":-15,"end":7},
      "airing_offsets":{"start":-15,"end":7,"source":"none"},
      "seek":15,
      "error":null,
      "warnings":[]
   },
   "user_info":{"position":0,"watched":false,"protected":false}
}
```

# http://_tablo_:8885/images/45869

The path to an image from the recording. Suitable as an icon for the recording itself.

The image_id from the recording details provide above returns a small jpeg image from the recording.
