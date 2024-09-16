# http://_tablo_:8885/settings/info

Returns system settings. These may be changed using the PATCH method with the altered values in the body.

```json
{
   "led":"dim",
   "recording_quality":"/settings/recording_qualities/8",
   "extend_live_recordings":false,
   "auto_delete_recordings":false,
   "exclude_duplicates":false,
   "fast_live_startup":true,
   "audio":"aac",
   "livetv_quality":"/settings/recording_qualities/5",
   "data_collection":true,
   "preferred_audio_track":"default"
}
```

# http://_tablo_:8885/settings/recording_qualities

Returns a list of the paths to support recording (and streaming) qualities available on the device.

```json
[
   "/settings/recording_qualities/10",
   "/settings/recording_qualities/8",
   "/settings/recording_qualities/5",
   "/settings/recording_qualities/3",
   "/settings/recording_qualities/2"
]
```

# http://_tablo_:8885/settings/recording_qualities/10

Returns details about a specific recording quality.

```json
{
   "object_id":10,
   "path":"/settings/recording_qualities/10",
   "name":"HD 1080 _ 10 Mbps, 720@60fps",
   "recommended":false,
   "available":true,
   "hourly_mb":4615
}

```

# http://_tablo_:8885/settings/recording_qualities/live

Returns a list of the paths to support live streaming qualities available on the device.

```json
[
   "/settings/recording_qualities/10",
   "/settings/recording_qualities/8",
   "/settings/recording_qualities/5",
   "/settings/recording_qualities/3",
   "/settings/recording_qualities/2"
]
```