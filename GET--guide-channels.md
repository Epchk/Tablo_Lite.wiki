Return a list of channels configured on the Tablo device.

# http://_tablo_:8885/guide/channels

```json
[
   "/guide/channels/357012",
   "/guide/channels/2912894",
   "/guide/channels/357025"
]
```

# http://_tablo_:8885/guide/channels/357025

Details about a specific channel.

```json
{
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
}
```