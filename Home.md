# Tablo Lite

A single page simple web UI for the Tablo OTA PVR device made by Nuvyyo LLC.

| [[Setup]] | [[Usage]] | [[API]] |
|---|---|---|

## Setup

The first time you load the Tablo Lite web page in a web browser, the Tablo Lite will prompt you to enter the IP Address of the Tablo device. Enter the IPv4 address in the typical xxx.xxx.xxx.xxx notation. The IP address entered will be saved in a cookie in the web browser for future use and the display will switch to the "home" screen.

If you need to rerun the setup, delete the cookie.

### Fully Offline

This web app will run without an Internet connection (although I'm not sure how long your Tablo device can handle it). To run fully offline, you need to get a copy of the hls.js video player library and change where the index.html file of Tablo Lite looks for it.

1. You can get hls.js from the [HLS.js repository](https://github.com/video-dev/hls.js/)
2. Then change the src where index.html picks up that javascript library `<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>`
   1. If you store it in the same place as the index.html file it should look like `<script src="hls.js"></script>`

## Usage

There are a series of icons along the left of the screen that are used to access the Tablo Lite functionality:

* **&#8962;** (Home) - Summary info and a list of channels configured in the Tablo. Clicking on a channel will being playing the live TV feed from the Tablo device.
* **&#9991;** (Recordings) - a list of the recordings saved on the device. Clicking on a recording name will begin playing the recording from the Tablo device.
* **&#9998;** (Schedule) - does not do anything yet but is planned to allow for managing scheduled recordings.
* **&#9881;** (Settings) - does not do anything yet but is planned to provide access to the Tablo device settings.
* **?** (About) - provide information about the Tablo Lite application and links to related websites (none are sponsors).

### Watching

The Tablo Lite application supports watching of live TV from the channel list on the Home screen or recordings from the Recordings screen. Clicking on an appropriate link from either of those screens switches to the Watch screen and starts loading the video/stream from the Tablo.

The video section dynamically adjusts the side of the playing video to suit the width of the browser window (in an upcoming release).

Recordings will stop automatically when they are done. To end them early press the "Stop" button before switching to a different view.

Live TV and recording playback will stop if you change the section you are displaying. You may notice that there is no guide data available in the channel listing. This is by design. You can get integrated guide data from the official [my.tablotv.com](http://my.tablotv.com) UI. If you want guide data and to use the Tablo Lite app, you can look for [3rd party guide listings](Guide-Data).

Closing the browser window/tab will also stop the stream/recording.

There is no functionality for saving your place or watch history.

## References

* [[tablo_ota API]] -- JavaScript API created for Tablo Lite.
* [[Tablo REST API Notes]] -- Notes on using the public REST API on the TabloTV device.

## Copyright

The Tablo Lite single page is released under the Apache 2.0 license. This license was chosen because the hls.js video player library uses that same license and is needed for the video player part to work.