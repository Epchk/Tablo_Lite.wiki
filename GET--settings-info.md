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
