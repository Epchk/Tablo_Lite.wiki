Public API provided by the vendor to identify the Tablo device(s) on your local network.

`GET https://api.tablotv.com/assocserver/getipinfo/`

```json
{
   "success": true,
   "cpes": [
      {
         "serverid": "SID_XXXXXXXXXXXX", 
         "host": "",
         "name": "Tablo", 
         "board": "dual", 
         "server_version": "2.2.42rc2225809", 
         "public_ip": "XXX.XXX.XXX.XXX", 
         "private_ip": "YYY.YYY.YYY.YYY", 
         "http": null, 
         "ssl": null, 
         "slip": null, 
         "roku": null, 
         "last_seen": "YYYY-MM-DD HH:MM:SS.SSSSSS+00:00", 
         "modified": "YYYY-MM-DD HH:MM:SS.SSSSSS+00:00", 
         "inserted": "YYYY-MM-DD HH:MM:SS.SSSSSS+00:00"
      }
   ]
}
```