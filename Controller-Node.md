> **⚠️ Note**<br>
> You are currently viewing the documentation for version 1.x of Node-RED Sony Audio. If you are looking for the documentation of the latest release, please look [here](https://github.com/jensrossbach/node-red-sony-audio/wiki).

Node for controlling a Sony audio device via the Audio Control API. The node sends requests to a Sony audio device and provides the returned result. The details of the request can be set via the node's configuration page. All settings (except the filters) can also be programmatically overridden, see input description below.

![Controller Node](img/controller_node.png)

The node also supports a low-level mode for cases where the built-in commands are not sufficient. Via specific attributes (see input description below), any request supported by the Sony Audio Control API can be sent to the device. See Sony <a href="https://developer.sony.com/develop/audio-control-api/api-references/api-overview-2">Audio Control API</a> reference for more details about the API methods and their parameters.

# Configuration
On the configuration page, you can configure various settings of the node. Optionally enter a name to be displayed - if omitted, "control: _command_" will be shown as name. You have to select the Sony audio device to talk to from the dropdown box (or create a new device configuration if not yet done).

In the topic field, you can enter a topic which will be included in the output messages. If left blank, any topic existing in the input message is passed through to the output messages. The topic can contain placeholders in the form `{{placeholder}}` to insert variable content. The following placeholders are supported:

| Placeholder  | Description                              |
|--------------|------------------------------------------|
| `device`     | The name of the device node              |
| `controller` | The name of this node                    |
| `host`       | The host name / IP address of the device |
| `service`    | The API service name                     |
| `method`     | The API method name                      |
| `version`    | The API version number                   |
| `command`    | The command of the request               |

The next two checkboxes control which outputs will be provided by the node. The _Filters_ checkbox enables or disables the group of filter output ports and the _Response_ checkbox enables or disables the response output port. See chapter [Outputs](#outputs) below for more information. The checkbox _Treat topic as command / request type_ controls if the node interprets the `msg.topic` property as alternative to command or low level request type overrides (see chapter [Input](#input) for more information).

![General Settings](img/controller_settings1.png)

The following dropdown box selects the command to send to the device including its parameters. Depending on the selected command, different widgets for configuring the command parameters appear.

![Command Settings](img/controller_settings2.png)

Below is a list of supported commands. The override column lists the commands as they have to be specified in `msg.command` or `msg.topic` for overriding the configured command (see chapter [Input](#input) below for more information).

|Command|Override|Description|
|----|----|----|
|Get Power Status|getPowerStatus|Retrieves the current power status of the device.|
|Power ON|powerOn|Switches on power of the device.|
|Power OFF|powerOff|Switches off power of the device (depending on the device and its configuration, this means either turning off power completely or going into standby mode).|
|Standby|standBy|Transitions the device into standby mode (not supported by all devices).|
|Get SW-Update Information|getSWUpdateInfo|Retrieves information if a firmware update is available for the device.|
|Reconnect|reconnect|Tries to reconnect to the device after a connection loss. This applies to the permanent connection to the device for receiving events and only has an effect if there is at least one receiver node running which lost the connection to the device.|
|Get Source|getSource|Retrieves the currently active audio source on a specific zone of the device.|
|Set Source|setSource|Sets the currently active audio source for a specific zone of the device. In case of a HDMI source, the port can be specified.|
|Get Volume Information|getVolumeInfo|Retrieves information about current volume and mute status on a specific zone of the device.|
|Set Volume|setVolume|Sets the current volume for a specific zone of the device. If _Relative Volume_ is checked, the value is a relative volume step, otherwise it is an absolute volume.|
|Mute|mute|Mutes the audio output on a specific zone of the device.|
|Unmute|unmute|Unmutes the audio output on a specific zone of the device.|
|Toggle Mute|toggleMute|Toggles between muted and unmuted audio output on a specific zone of the device.|
|Get Sound Settings|getSoundSettings|Retrieves a specific or all current sound settings on the device.|
|Set Sound Settings|setSoundSettings|Sets (if required multiple) sound settings on the device. In the settings list you can add new rows each representing a sound setting. You can choose the setting from the dropdown box and then depending on the selected setting, either turn the setting on or off, or select the setting's value from a second dropdown box.|
|Get Speaker Settings|getSpeakerSettings|Retrieves a specific or all current speaker settings on the device.|
|Set Speaker Settings|setSpeakerSettings|Sets (if required multiple) speaker settings on the device. In the settings list you can add new rows each representing a speaker setting. You can choose the setting from the dropdown box and then depending on the selected setting, either select the setting's value from a second dropdown box or change its value in the numeric input box.|
|Get Playback Settings|getPlaybackSettings|Retrieves a specific or all current playback mode settings on the device.|
|Set Playback Settings|setPlaybackSettings|Sets (if required multiple) playback mode settings on the device. In the settings list you can add new rows each representing a playback mode setting. You can choose the mode type from the dropdown box and then select the mode's value from a second dropdown box.|
|Stop|stop|Stops the current audio playback on a specific zone of the device.|
|Toggle Pause|togglePause|Toggles between paused and playing state on a specific zone of the device.|
|Skip Previous|skipPrev|Skips to the previous or the beginning of currently playing content on a specific zone of the device.|
|Skip Next|skipNext|Skips to the next content on a specific zone of the device.|
|Scan Backward|scanBackward|Scans forward in the currently playing content on a specific zone of the device.|
|Scan Forward|scanForward|Scans backward in the currently playing content on a specific zone of the device.|

If the filter output ports are enabled, filters for post processing the response from the device can be configured in the last section. See [Filters](https://github.com/jensrossbach/node-red-contrib-sony-audio/wiki/Filters) page for more information on how to setup the filters.

# Input
The input message is used to trigger and programmatically configure the controller node. Depending on the provided attributes, either the node's configuration can be overridden or a low-level request can be sent to the Audio Control API.

## Configuration Overriding
By providing any of the following attributes in the input message, the corresponding settings from the node configuration are overridden.

| Property                         | Type                    | Description                                                            |
|----------------------------------|-------------------------|------------------------------------------------------------------------|
| `msg.command`                    | String                  | Overrides selected command                                             |
| `msg.payload.source.scheme`      | String                  | Overrides selected source (scheme part)                                |
| `msg.payload.source.resource`    | String                  | Overrides selected source (resource part)                              |
| `msg.payload.source.port`        | Number                  | Overrides port number                                                  |
| `msg.payload.source.preset`      | Number                  | Overrides preset number                                                |
| `msg.payload.volume.absolute`    | Number                  | Overrides volume (_Relative Volume_ unchecked)                         |
| `msg.payload.volume.relative`    | Number                  | Overrides volume (_Relative Volume_ checked)                           |
| `msg.payload.settings`           | Array                   | Overrides list of sound, speaker or playback mode settings             |
| `msg.payload.settings[n].target` | String                  | Overrides selected type of sound, speaker or playback mode setting     |
| `msg.payload.settings[n].value`  | String, Number, Boolean | Overrides selected sound, speaker or playback mode setting value       |
| `msg.payload.target`             | String                  | Overrides selected sound, speaker or playback mode setting to retrieve |
| `msg.payload.zone`               | Number                  | Overrides zone number (0 correponds to _All Zones_ checked)            |

If _Treat topic as command / request type_ in the _Input_ section is activated, the command can alternatively be overridden via the `msg.topic` property.

Only certain combinations are meaningful, see the following table.

|Command|source|volume|settings|target|zone|
|-------|:----:|:----:|:------:|:----:|:--:|
|getPowerStatus| | | | | |
|powerOn| | | | | |
|powerOff| | | | | |
|standBy| | | | | |
|getSWUpdateInfo| | | | | |
|getSource| | | | |✔|
|setSource|✔| | | |✔|
|getVolumeInfo| | | | |✔|
|setVolume| |✔| | |✔|
|mute| | | | |✔|
|unmute| | | | |✔|
|toggleMute| | | | |✔|
|getSoundSettings| | | |✔| |
|setSoundSettings| | |✔| | |
|getSpeakerSettings| | | |✔| |
|setSpeakerSettings| | |✔| | |
|getPlaybackSettings| | | |✔| |
|setPlaybackSettings| | |✔| | |
|stop| | | | |✔|
|togglePause| | | | |✔|
|skipPrev| | | | |✔|
|skipNext| | | | |✔|
|scanBackward| | | | |✔|
|scanForward| | | | |✔|

The command _setVolume_ supports a simple alternative to specify the target volume by providing the volume in form of a payload of type 'number'. Use the command suffix (see below) in this case to tell the node if the volume is absolute or relative.

The commands _getPowerStatus_, _getSWUpdateInfo_, _getVolumeInfo_ and _setVolume_ can be extended with a suffix in the form `command:suffix`. The suffix is only relevant when specifying the volume as payload of type 'number' or when using the auto filter in order to tell the filter what to filter for. The following suffixes are supported:

| Command         |Suffix           |Description                                 |
|-----------------|-----------------|--------------------------------------------|
| getPowerStatus  | _(none)_        | Filter for powered status                  |
| getPowerStatus  | powered         | Filter for powered status                  |
| getPowerStatus  | poweredExplicit | Filter for powered status (explicit)       |
| getPowerStatus  | standby         | Filter for standby status                  |
| getPowerStatus  | standbyExplicit | Filter for standby status (explicit)       |
| getSWUpdateInfo | _(none)_        | Filter for software update info            |
| getSWUpdateInfo | explicit        | Filter for software update info (explicit) |
| getVolumeInfo   | _(none)_        | Filter for absolute volume                 |
| getVolumeInfo   | absolute        | Filter for absolute volume                 |
| getVolumeInfo   | relative        | Filter for relative volume                 |
| getVolumeInfo   | muted           | Filter for mute status                     |
| setVolume       | absolute        | Payload contains absolute volume           |
| setVolume       | relative        | Payload contains relative volume           |

For more details to the input message attributes, please also check the [Filters](https://github.com/jensrossbach/node-red-contrib-sony-audio/wiki/Filters) page.

## Low-Level Request
To send a low-level request to the Audio Control API, i.e. a request which is directly understood by the device, _Enable low-level override_ in the _Input_ section must be activated and the following attributes according to the Sony Audio Control API specification are required in the input message.

| Property      | Type   | Description                    |
|---------------|--------|--------------------------------|
| `msg.service` | String | The API service name           |
| `msg.method`  | String | The API method name            |
| `msg.version` | String | The API version number         |
| `msg.payload` | Object | The parameters of the request  |

If _Treat topic as command / request type_ in the _Input_ section is activated, the type of the low-level request can alternatively be overridden via the `msg.topic` property. The topic must be provided in the form "`service`/`method`/`version`".

If you want to chain multiple controller nodes via response message without the need to do low-level requests, you should deactivate _Enable low-level override_ in order to prevent subsequent nodes in the chain from interpreting the low-level information in the response message as low-level request.

For more information on how to form a request, please refer to the Sony [Audio Control API](https://developer.sony.com/develop/audio-control-api/api-references/api-overview-2) reference. Please note that although the Audio Control API requires the payload to be encapsulated in an array, this must not be done for the low-level request as the node automatically does the encapsulation. For methods that do not have parameters, `msg.payload` must be set to `null`.

## Examples
The following examples are JSON representations of the complete input message.

```javascript
// set absolute volume to 12 on zone 2 (via command)
{
    "command": "setVolume",
    "payload":
    {
        "volume":
        {
            "absolute": 12
        },
        "zone": 2
    }
}

// set source to HDMI port 4 (via command using topic)
{
    "topic": "setSource",
    "payload":
    {
        "source":
        {
            "scheme": "extInput",
            "resource": "hdmi",
            "port": 4
        }
    }
}

// pause playback on zone 1 (via low-level request)
{
    "service": "avContent",
    "method": "pausePlayingContent",
    "version": "1.1",
    "payload":
    {
        "output": "extOutput:zone?zone=1"
    }
}

// get sound setting for clearAudio (via low-level request using topic)
{
    "topic": "audio/getSoundSettings/1.1",
    "payload":
    {
        "target": "clearAudio"
    }
}
```

# Outputs
The node provides a variable number of output ports depending on the configuration. There is one output port for the raw response as well as a variable number of outputs depending on the filter configuration. Any errors occurring during execution of the node can be handled using a catch node.

## Filters
If enabled, the filter output ports provide filtered result data according to the configured filters. The number of filter output ports is determined by the number of filters whereat each filter gets a dedicated output assigned. When there is a response from the device arriving and a filter matches (i.e. it can handle the method of the request), it will process the response and send a message with filtered data on its dedicated output. If multiple filters match the response, there will be multiple output messages sent.

The filtered data is contained in the `msg.payload` property of the output messages, see [Filters](https://github.com/jensrossbach/node-red-contrib-sony-audio/wiki/Filters) page for a description of the message format. If the input message contains a `msg.topic` property or a topic has been specified in the configuration, the output messages contain a `msg.topic` property with placeholders being substituted by dynamic content.

## Response
If enabled, the response output port provides the raw / low-level response as sent by the Audio Control API in case the node's operation succeeded. The message has the following format:

| Property      | Type   | Description                                                |
|---------------|--------|------------------------------------------------------------|
| `msg.topic`   | String | The topic from the input message or from the configuration |
| `msg.service` | String | The API service name                                       |
| `msg.method`  | String | The API method name                                        |
| `msg.version` | String | The API version number                                     |
| `msg.payload` | Object | The result data of the response                            |

Please note that although the Audio Control API sends the result data encapsulated in an array, this is not the case for the `msg.payload` property as the node automatically decapsulates that information. For reponses that do not contain result data, `msg.payload` is `null`.
