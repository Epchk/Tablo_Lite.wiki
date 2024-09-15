Provides useful information about the subscription used by the TabloTV device.

* _returned_.subscriptions[0].state = "expired" means that there is no currently active subscription for Guide data.

# http://_tablo_:8885/account/subscription

```json
{
    "services":{
      "guide_data":{
         "selected":true,
         "active":false
      },
      "cloud_dvr":null,
      "deprecated":"use subscriptions[] instead"
   },
   "state":"expired",
   "trial":null,
   "offered_option":null,
   "registration":{
     "url":"https://account.tablotv.com/",
      "identifier":"XX-XXXXXXX"
   },
   "subscriptions":[
      {
         "kind":"guide",
         "state":"expired",
         "name":"Guide Data Service",
         "title":"Guide Data Service",
         "deprecated":"name, use title",
         "expires":null,
         "registration_url":"https://account.tablotv.com/",
         "registration_identifier":"XX-XXXXXXX",
         "subtitle":"",
         "description":"Includes rich TV guide data, one-touch-series recording, and other advanced features.",
         "actions":[],
         "warnings":[]
      }
   ]
}
```