# http://_tablo_:8885/settings/recording_qualities

Returns a list of the paths to supported qualities available on the device.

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

# http://_tablo_:8885/settings/recording_qualities/live AND http://_tablo_:8885/settings/recording_qualities/recording

Returns a list of the paths to support live (or recording) streaming qualities available on the device. It is possible that the device may support different qualities for live vs recordings.

```json
[
   "/settings/recording_qualities/10",
   "/settings/recording_qualities/8",
   "/settings/recording_qualities/5",
   "/settings/recording_qualities/3",
   "/settings/recording_qualities/2"
]
```