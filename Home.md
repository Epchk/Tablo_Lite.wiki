# &#10070; Tablo Lite

## Installation

Currently the entire Tablo Lite application is a single html file. Save the index.html file from the repository to your web server or even local drive and load it from a web browser. Note that the web browser must be on the same subnet as the Tablo device you want to control with it.

## Setup

The first time you load the Tablo Lite web page in a web browser, the Tablo Lite will prompt you to enter the IP Address of the Tablo device. Enter the IPv4 address in the typical xxx.xxx.xxx.xxx notation. The IP address entered will be saved in a cookie in the web browser for future use and the display will switch to the "home" screen.

If you need to rerun the setup, delete the cookie.

## Usage

There are a series of icons along the left of the screen that are used to access the Tablo Lite functionality:

* **&#8962;** (Home) - Summary info and a list of channels configured in the Tablo. Clicking on a channel will being playing the live TV feed from the Tablo device.
* **&#9991;** (Recordings) - a list of the recordings saved on the device. Clicking on a recording name will begin playing the recording from the Tablo device.
* **&#9998;** (Schedule) - does not do anything yet but is planned to allow for managing scheduled recordings.
* **&#9881;** (Settings) - does not do anything yet but is planned to provide access to the Tablo device settings.
* **?** (About) - provide information about the Tablo Lite application and links to related websites (none are sponsors).

### Watching

The Tablo Lite application supports watching of live TV from the channel list on the Home screen or recordings from the Recordings screen. Clicking on an appropriate link from either of those screens switches to the Watch screen and starts loading the video/stream from the Tablo.

The video is displayed in a 1280x720 (720p) window.

Recordings will stop automatically when they are done. To end them early press the "Stop" button before switching to a different view.

Live TV will not stop automatically. To end the TV stream, press the "Stop" button before switching to a different view.

Closing the browser window/tab will also stop the stream/recording.

There is no functionality for saving your place or watch history.

## Copyright

The Tablo Lite single page is released under the Apache 2.0 license. This license was chosen because the hls.js video player library uses that same license and is needed for the video player part to work.