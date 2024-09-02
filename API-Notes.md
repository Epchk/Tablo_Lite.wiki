* [[Endpoint: /batch]]

#Notes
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

I can almost create a new scheduled recording. If only I could figure out the details I need.

`curl -v -X POST "http://TABLO_IP:8885/guide/programs" -d '{"duration":1800,"channel":"/guide/channels/357012","title":"new test recording","kind":"once"}';`

results in

`{"error":{"code":"invalid_post_data","details":"title,duration,channel,kind","description":"Missing one or more required data items."}}'

* _title_ should just be a string. it's usually called _show_title_
* _channel_ might be the path to a channel element OR just the number (I've tried both) It's usually called _channel_path_
* _duration_ is always measured in seconds anywhere else it shows up in the REST API
* _kind_ I have no idea what this is supposed to be since it doesn't show up anywhere else.
### OLD NOTES

It appears that issuing a PATCH to a channel triggers an unauthorized error (as opposed to a not_found error). This might indicate that this is at least one way that a new schedule could be created. (or it just won't work).

`curl -v -X PATCH "http://_TABLO-IP_:8885/guide/channels/_CHANNEL-ID_" -d '{ "scheduled": true }'; echo`

`> PATCH /guide/channels/_CHANNEL-ID_ HTTP/1.1`

`> Host: <tablo_ip>:8885`

`> User-Agent: curl/8.9.1`

`> Accept: */*`

`> Content-Length: 21`

`> Content-Type: application/x-www-form-urlencoded`

`>`

`* upload completely sent off: 21 bytes`

`* HTTP 1.0, assume close after body`

`< HTTP/1.0 401 Unauthorized`

`< content-type: application/json`

`< content-length: 87`

`<`

`* shutting down connection #0`

`{"error":{"code":"unauthorized","details":null,"description":"Authentication failure"}}`

* _TABLO-IP_ is the ip address of the device
* _CHANNEL-ID_ is obtained using a get request to the /guide/channels endpoint.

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
