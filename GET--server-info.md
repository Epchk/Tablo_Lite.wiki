Provides information about the device itself

* _return_.name - the assigned name of the device
* _return_.local_address - the ip address assigned to it. You probably already have this if you can connect to it.
* _return_.model.tuners - the number of tuners in the device.

# http://_tablo_:8885/server/info

```json
{
   "server_id":"SID_XXXXXXXXXXXX",
   "name":"Tablo",
   "timezone":"",
   "version":"2.2.42",
   "local_address":"XXX.XXX.XXX.XXX",
   "setup_completed":true,
   "build_number":2000000,
   "model":{
      "wifi":true,
      "tuners":2,
      "type":"dual",
      "name":"Tablo 2-Tuner"
   },
   "availability":"ready",
   "cache_key":"XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
   "product":"tablo"
}
```