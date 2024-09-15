Status of the tuners in the device.

* _return_.in_use - if the tuner is currently in-use or not
* _return_.channel - path to the channel that is currently being played (if any)
* _return_.recording - path to the airing currently being recorded (if any)

# http://_tablo_:8885/server/tuners

```json
[
   {"in_use":false,"channel":null,"recording":null},
   {"in_use":false,"channel":null,"recording":null}
]
```