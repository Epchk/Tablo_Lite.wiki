The PATCH method can be used to change a setting.

# http://_tablo_:8885/settings/info

**Body:** `{"livetv_quality":"/settings/recording_qualities/8"}`

```json
{
   "led":"dim",
   "recording_quality":"/settings/recording_qualities/8",
   "extend_live_recordings":false,
   "auto_delete_recordings":false,
   "exclude_duplicates":false,
   "fast_live_startup":true,
   "audio":"aac",
   "livetv_quality":"/settings/recording_qualities/8",
   "data_collection":true,
   "preferred_audio_track":"default"
}
```