## Setup

The first time you load the Tablo Lite web page in a web browser, the Tablo Lite will prompt you to enter the IP Address of the Tablo device. Enter the IPv4 address in the typical xxx.xxx.xxx.xxx notation. The IP address entered will be saved in a cookie in the web browser for future use and the display will switch to the "home" screen.

You can also set a URL of a guide data service of your choice. This will be the link you are sent to when you choose "guide data" from the "home" section. Some examples:


- https://www.ontvtonight.com/ca/guide/
-    https://www.tvpassport.com/tv-listings
-    https://tvlistings.zap2it.com/

If you need to rerun the setup, delete the cookie.

### Fully Offline

This web app will run without an Internet connection (although I'm not sure how long your Tablo device can handle it). To run fully offline, you need to get a copy of the hls.js video player library and change where the index.html file of Tablo Lite looks for it.

1. You can get hls.js from the [HLS.js repository](https://github.com/video-dev/hls.js/)
2. Then change the src where index.html picks up that javascript library `<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>`
   1. If you store it in the same place as the index.html file it should look like `<script src="hls.js"></script>`