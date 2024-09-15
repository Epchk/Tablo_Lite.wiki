Status of connected hard drives. 

* _return_[0].name - the name the hard drive reports
* _return_[0].size_mib - the total capacity in megabytes
* _return_[0].usage - how much has been used in megabytes
* _return_[0].free - how much is still available in megabytes

# http://_tablo_:8885/server/harddrives

```json
[
   {
      "error":null,
      "connected":true,
      "format_state":"authorized",
      "name":"WD My Passport 071A 2011 (1000 GB)",
      "busy_state":"ready",
      "kind":"external",
      "size":984345821184,
      "size_mib":938745,
      "usage":493560090624,
      "usage_mib":470695,
      "free":490785730560,
      "free_mib":468049,
      "limit":984345821184,
      "limit_mib":938745
   }
]
```