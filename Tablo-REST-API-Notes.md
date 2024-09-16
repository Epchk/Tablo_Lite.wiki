Be sure to also check https://jessedp.github.io/tablo-api-docs/#tablo-api-introduction

# Public TabloTV API Calls

The TabloTV device provides a REST API listener on port 8885. A public API is provided to help your program find the available tablotv devices on your local network.

* [[GET api.tablotv.com/assocserver/getinfo]]

## Account

* [[GET /account/subscription]]

## Server

* [[GET /server/capabilities]]
* [[GET /server/info]]
* [[GET /server/update/info]]
* [[GET /server/update/check]]
* [[GET /server/tuners]]
* [[GET /server/harddrives]]
* [[GET /server/guide/status]]

## Guide

* [[GET /guide/channels]]
* [[GET /guide/airings]]
* [[POST /guide/programs]]
* GET /guide/shows
* GET /guide/movies
* GET /guide/series
   + GET /guide/series/_object_id_/seasons
   + GET /guide/series/_object_id_/episodes
* GET /guide/sports

## Storage

* [[GET /storage/info]]

## Recordings

* [[GET /recordings/airings]]
* GET /recordings/channels
* GET /recordings/shows
* GET /recordings/movies
* GET /recordings/series
   + GET /recordings/series/episodes/_object_id_
* GET /recordings/sports
   + GET /recordings/sports/event/_object_id_


## Settings

* [[GET /settings/info]]
* [[PATCH /settings/info]]
* [[GET /settings/recording_qualities]]

## Batch

* [[POST /batch]]

## Unclear Purpose

* [[GET /notifications/stream]]

## PVR

* [[GET /pvr]]

# Old Notes

## Enable/Disable a Scheduled Recording

>PATCH http://_TABLO-IP_:8885/_ENDPOINT_

with a body of:

`{ "scheduled": true }`

or

`{ "scheduled": false }`

* _TABLO-IP_ is the ip address of the device
* _ENDPOINT_ is found by obtaining a list of already scheduled airings and using one of the returned endpoints:

# References

* [Tablo API Introduction - unofficial](https://jessedp.github.io/tablo-api-docs/#tablo-api-introduction)

