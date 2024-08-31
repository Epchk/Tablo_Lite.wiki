>GET http://192.168.89.120:8887/guide/programs?state=scheduled
Response:
>["/guide/programs/2903094"]

>POST http://192.168.89.120:8887/batch
> body: ["/guide/programs/2903094"]
Response:
>{"/guide/programs/2903094":{"object_id":2903094,"path":"/guide/programs/2903094","schedule":{"rule":"all","channel_path":"/guide/channels/357007","offsets":{"start":0,"end":0,"source":"none"}},"schedule_rule":"all","config":{"title":"My Best Friend's Wedding","channel_path":"/guide/channels/357007","duration":9000,"kind":"once","once":{"year":2024,"month":8,"day":31,"hour":13,"minute":0,"timezone":"America/Toronto"}},"program":{"title":"My Best Friend's Wedding"},"show_counts":{"airing_count":1,"conflicted_count":0,"scheduled_count":1},"keep":{"rule":"none","count":null},"recordings_path":null}}

> {"/guide/programs/2903094":{
> 	"object_id":2903094,
> 	"path":"/guide/programs/2903094",
> 	"schedule":{
> 		"rule":"all",
> 		"channel_path":"/guide/channels/357007",
> 		"offsets":{
> 			"start":0,
> 			"end":0,
> 			"source":"none"
> 	}},
> 	"schedule_rule":"all",
> 	"config":{
> 		"title":"My Best Friend's Wedding",
> 		"channel_path":"/guide/channels/357007",
> 		"duration":9000,
> 		"kind":"once",
> 		"once":{
> 			"year":2024,
> 			"month":8,
> 			"day":31,
> 			"hour":13,
> 			"minute":0,
> 			"timezone":"America/Toronto"
> 	}},
> 	"program":{
> 		"title":"My Best Friend's Wedding"
> 	},
> 	"show_counts":{
> 		"airing_count":1,
> 		"conflicted_count":0,
> 		"scheduled_count":1
> 	},
> 	"keep":{
> 		"rule":"none",
> 		"count":null
> 	},
> 	"recordings_path":null
> }}

# scheduling from live tv listings

This makes no sense. I can see where the request is made but not where it send the request to the API.

> GET http://192.168.89.120:8887/views/guide/airings_by_channel?start=2024-08-31T21%3A00%3A00.000Z&duration=5400&channels[]=357012&channels[]=357007&channels[]=357011&channels[]=1867220&channels[]=357024&channels[]=357026&channels[]=2044360&channels[]=2044361


Error: this.requestMonitor is undefined undefined
2024-08-31T15:49:50.919Z [MenuManager] focus: Live TV [9f5fbfca8aaf464b619867d241f404005d848bd7.js:129:1337748](http://my.tablotv.com/9f5fbfca8aaf464b619867d241f404005d848bd7.js)
2024-08-31T15:55:06.381Z [ScheduleItems] Query container: 
Object { x1: 0, y1: 480, x2: 2800, y2: 539 }
 start: 1725118200000 end: 1725143400000 channels: 
Array [ 2044362 ]
[9f5fbfca8aaf464b619867d241f404005d848bd7.js:129:1337748](http://my.tablotv.com/9f5fbfca8aaf464b619867d241f404005d848bd7.js)
2024-08-31T15:55:06.381Z [XHR] GET http://192.168.89.120:8887/views/guide/airings_by_channel?start=2024-08-31T15%3A30%3A00.000Z&duration=25200&channels[]=2044362 null
