# Public TabloTV API Calls

The TabloTV device provides a REST API listener on port 8885. A public API is provided to help your program find the available tablotv devices on your local network.

* [[GET api.tablotv.com/assocserver/getinfo]]

## Account

* [[GET /account/subscription]]

## Server

* [[GET /server/capabilities]]
* [[GET /server/info]]
* [[GET /server/update/info]]
* [[GET /server/tuners]]
* [[GET /server/harddrives]]
* [[GET /server/guide/status]]

## Guide

* [[GET /guide/channels]]
* [[GET /guide/airings]]
* [[POST /guide/programs]]

## Storage

* [[GET /storage/info]]

## Recordings

* [[GET /recordings/airings]]

## Settings

* [[GET /settings/info]]
* [[PATCH /settings/info]]

## Batch

* [[POST /batch]]

# Old Notes

## Enable/Disable a Scheduled Recording

>PATCH http://_TABLO-IP_:8885/_ENDPOINT_

with a body of:

`{ "scheduled": true }`

or

`{ "scheduled": false }`

* _TABLO-IP_ is the ip address of the device
* _ENDPOINT_ is found by obtaining a list of already scheduled airings and using one of the returned endpoints:

>GET http://_TABLO-IP_:8885/guide/airings

The response looks like:

>[
>  "/guide/series/episodes/2271819",
>  "/guide/movies/airings/2267295",
>  "/guide/sports/events/2265867",
>  "/guide/programs/airings/2903095"
>]

* "series", "movies", "sports" all require a guide subscription
* "programs" are manually scheduled

## Creating a NEW Scheduled Recording

`curl -v -X POST "http://192.168.89.120:8885/guide/programs" -d '{"schedule":{"rule":"all","offsets":{"start":0,"end":0,"source":"none"}},"schedule_rule":"all","config":{"title":"test","channel_path":"/guide/channels/357025","duration":3600,"kind":"once","once":{"year":2025,"month":9,"day":2,"hour":20,"minute":0,"timezone":"America/Toronto"}},"program":{"title":"test"},"show_counts":{"airing_count":1,"conflicted_count":0,"scheduled_count":1},"keep":{"rule":"none","count":null},"recordings_path":null}'; echo`

results in

`{"object_id":2904491,"path":"/guide/programs/2904491","schedule":{"rule":"all","channel_path":"/guide/channels/357025","offsets":{"start":0,"end":0,"source":"none"}},"schedule_rule":"all","config":{"title":"test","channel_path":"/guide/channels/357025","duration":3600,"kind":"once","once":{"year":2025,"month":9,"day":2,"hour":20,"minute":0,"timezone":"America/Toronto"}},"program":{"title":"test"},"show_counts":{"airing_count":1,"conflicted_count":0,"scheduled_count":1},"keep":{"rule":"none","count":null},"recordings_path":null}`

# References

* [Tablo API Introduction - unofficial](https://jessedp.github.io/tablo-api-docs/#tablo-api-introduction)


# Random Notes (probably incoherent)

Request:
>GET http[]()://192.168.89.120:8887/guide/programs?state=scheduled

Response:
>["/guide/programs/2903094"]

Request:
>POST http[]()://192.168.89.120:8887/batch
> body: ["/guide/programs/2903094"]

Response:
>{"/guide/programs/2903094":{"object_id":2903094,"path":"/guide/programs/2903094","schedule":{"rule":"all","channel_path":"/guide/channels/357007","offsets":{"start":0,"end":0,"source":"none"}},"schedule_rule":"all","config":{"title":"My Best Friend's Wedding","channel_path":"/guide/channels/357007","duration":9000,"kind":"once","once":{"year":2024,"month":8,"day":31,"hour":13,"minute":0,"timezone":"America/Toronto"}},"program":{"title":"My Best Friend's Wedding"},"show_counts":{"airing_count":1,"conflicted_count":0,"scheduled_count":1},"keep":{"rule":"none","count":null},"recordings_path":null}}

## scheduling from live tv listings

The following was obtained using Web Developer tools to watch the flow of network activity when scheduling a recording through the live TV interface on the official web application. I can see where the request for details is made but not where it send the request to the API.

> GET http[]()://192.168.1.12:8887/views/guide/airings_by_channel?start=2024-08-31T21%3A00%3A00.000Z&duration=5400&channels[]=357012&channels[]=357007&channels[]=357011&channels[]=1867220&channels[]=357024&channels[]=357026&channels[]=2044360&channels[]=2044361


Error: this.requestMonitor is undefined undefined
2024-08-31T15:49:50.919Z [MenuManager] focus: Live TV [9f5fbfca8aaf464b619867d241f404005d848bd7.js:129:1337748](http[]()://my.tablotv.com/9f5fbfca8aaf464b619867d241f404005d848bd7.js)
2024-08-31T15:55:06.381Z [ScheduleItems] Query container: 
Object { x1: 0, y1: 480, x2: 2800, y2: 539 }
 start: 1725118200000 end: 1725143400000 channels: 
Array [ 2044362 ]
[9f5fbfca8aaf464b619867d241f404005d848bd7.js:129:1337748](http[]()://my.tablotv.com/9f5fbfca8aaf464b619867d241f404005d848bd7.js)
2024-08-31T15:55:06.381Z [XHR] GET http[]()://192.168.1.12:8887/views/guide/airings_by_channel?start=2024-08-31T15%3A30%3A00.000Z&duration=25200&channels[]=2044362 null
