# Tablo OTA JavaScript API

_this page is a work in progress_

## function tsetIPv4Addr(ip_address)

Set the IPv4 Address of the Tablo device.

`tsetIPv4Addr("192.168.1.10");`

## async function tgetChannelList()

Returns a list of paths to channel details of the channels configured on the Tablo.

## async function tgetServerInfo()

Returns information about the Tablo.

## async function tgetHarddrive()

Returns a list of attached storage devices.

## async function tgetScheduledRecordings()

Returns a list of paths to scheduled recordings.

## async function tScheduleNewRecording(title, year, month, day, hour, minute, duration, channel_path)

Inserts a new schedule into the list of scheduled recordings and returns the details of the one just scheduled.

## async function tRemoveSchedule(path)

Removes the identified scheduled recording from the list of scheduled recordings.

## async function tgetRecordings()

Returns a list of paths to completed recording details. For the actual stream of the recording see tgetWatchDetails()

## async function tRemoveRecording(path)

Removes the identified recording, freeing up disk space on the hard drive. There is no way to undo this.

## async function tgetWatchDetails(path)

Provides details about the recording, including the URL to start streaming it. Additional details can also be found through the tgetDetails(path) and tbatchDetails(list) functions.

## async function tgetSettings()

Provides the Tablo device settings. This is different from the tgetServerInfo().

## async function tbatchDetails(list)

Provide details of a given list of channel/schedule/recording paths. These may be obtained from the tgetChannelList(), tgetScheduledRecordings(), and tgetRecordings() functions. Each of which returns a list of paths.
