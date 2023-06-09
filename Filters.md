> **⚠️ Note**<br>
> You are currently viewing the documentation for version 1.x of Node-RED Sony Audio. If you are looking for the documentation of the latest release, please look [here](https://github.com/jensrossbach/node-red-sony-audio/wiki).

Filters can be used for both controller and receiver node. They filter the output data by certain criteria.

The filters are configured by a list which can be extended or reduced as needed. Use the button under the list to add new filters, use the 'x' button on the right side of each filter to delete it or drag the filter rows to reorder the list. Each filter gets a dedicated output assigned which is indicated on the right side of the filter. Via the dropdown box, you can select the filter, some filters have further selection possibilities. The following filters are supported.

![Filter Settings](img/filter_settings.png)

### Auto
Automatically selects the filter depending on the command (controller node) or notification (receiver node). In case of a controller node, use command suffixes to further configure the filter programmatically.

### Powered
Results in `true` or `false` of the `msg.payload` depending on wether the device is powered on or not. If _Explicit_ is checked, a message is sent only if the result is `true`.

### Standby
Results in `true` or `false` of the `msg.payload` depending on wether the device is in standby mode or not. If _Explicit_ is checked, a message is sent only if the result is `true`.

### Software Update
Results in `true` or `false` of the `msg.payload` depending on wether a software update is available for the device or not. If _Explicit_ is checked, a message is sent only if the result is `true`.

### Source
Extracts the source from the response. The `msg.payload` is an object with the following format:

| Property             | Type   | Description                                             |
|----------------------|--------|---------------------------------------------------------|
|`msg.payload.scheme`  | String | The source's scheme                                     |
|`msg.payload.resource`| String | The source's resource                                   |
|`msg.payload.port`    | Number | The port in case of an HDMI, video or line input source |

The following combinations are possible:

|scheme  |resource|port|preset|
|--------|--------|----|------|
|extInput|tv      |    |      |
|extInput|sat-catv|    |      |
|extInput|hdmi    |1..9|      |
|extInput|video   |1..9|      |
|extInput|sacd-cd |    |      |
|extInput|bd-dvd  |    |      |
|extInput|line    |1..9|      |
|extInput|btAudio |    |      |
|extInput|game    |    |      |
|extInput|source  |    |      |
|storage |usb1    |    |      |
|dlna    |music   |    |      |
|radio   |fm      |    |1..9  |

### Absolute Volume
Extracts the absolute volume from the response. Depending on wether a specific or all zones have been requested by the command, the `msg.payload` is either a single attribute or an array. If the volume is not associated with a specific zone, the attribute is a number, otherwise it is an object with the following format:

| Property                                      | Type   | Description         |
|-----------------------------------------------|--------|---------------------|
|`msg.payload.volume`<br>`msg.payload[n].volume`| Number | The absolute volume |
|`msg.payload.zone`<br>`msg.payload[n].zone`    | Number | The associated zone |

### Relative Volume
Extracts the relative volume from the response. Depending on wether a specific or all zones have been requested by the command, the `msg.payload` is either a single attribute or an array. If the volume is not associated with a specific zone, the attribute is a number, otherwise it is an object with the following format:

| Property                                      | Type   | Description         |
|-----------------------------------------------|--------|---------------------|
|`msg.payload.volume`<br>`msg.payload[n].volume`| Number | The absolute volume |
|`msg.payload.zone`<br>`msg.payload[n].zone`    | Number | The associated zone |

### Muted
Extracts the mute state from the response. Depending on wether a specific or all zones have been requested by the command, the `msg.payload` is either a single attribute or an array. If the mute state is not associated with a specific zone, the attribute is a boolean, otherwise it is an object with the following format:

| Property                                    | Type    | Description         |
|---------------------------------------------|---------|---------------------|
|`msg.payload.muted`<br>`msg.payload[n].muted`| Boolean | The mute state      |
|`msg.payload.zone`<br>`msg.payload[n].zone`  | Number  | The associated zone |

### Sound Setting
Extracts sound settings from the response. Depending on wether a specific or all sound settings have been requested by the command, the `msg.payload` is either a single attribute or an array. The format depends on the type of sound setting as shown below:

|Setting     |Format |
|------------|-------|
|soundField  |String |
|voice       |String |
|clearAudio  |Boolean|
|nightMode   |Boolean|
|footballMode|Boolean|

For possible values of settings `soundField` and `voice`, please refer to API specification of method [getSoundSettings](https://developer.sony.com/develop/audio-control-api/api-references/api-overview-2#_getsoundsettings_v1_1). The boolean type values indicate if the setting is enabled or disabled.

### Speaker Setting
Extracts speaker settings from the response. Depending on wether a specific or all sound settings have been requested by the command, the `msg.payload` is either a single attribute or an array. The format depends on the type of speaker setting as shown below:

|Setting             |Format|
|--------------------|------|
|inCeilingSpeakerMode|String|
|speakerSelection    |String|
|frontLLevel         |Number|
|frontRLevel         |Number|
|centerLevel         |Number|
|surroundLLevel      |Number|
|surroundRLevel      |Number|
|surroundcBackLevel  |Number|
|surroundBackLLevel  |Number|
|surroundBackRLevel  |Number|
|heightLLevel        |Number|
|heightRLevel        |Number|
|subwooferLevel      |Number|

The setting `inCeilingSpeakerMode` can have one of the following values: `off`, `front`, `front&center`

The setting `speakerSelection` can have one of the following values: `off`, `speakerA`, `speakerB`, `speakerA_B`

The number type values denote the corresponding level between -10 and 10.

### Playback Mode
Extracts playback mode settings from the response. Depending on wether a specific or all playback mode settings have been requested by the command, the `msg.payload` is either a single attribute or an array. The format is always a string.

For possible values of settings `playType`, `repeatType` and `shuffleType`, please refer to API specification of method [getPlaybackModeSettings](https://developer.sony.com/develop/audio-control-api/api-references/api-overview-2#_getplaybackmodesettings_v1_0).

### Custom
The custom filter gives you the ability to define your own filter based on a JSONata expression.

![Custom Filter](img/filter_settings_custom.png)

There are several ways how to provide the expression using the dropdown menu:

|Selection |Description|
|----------|-----------|
|![global](img/input_type_global.png)|Loads the expression from the specified global context variable.|
|![flow](img/input_type_flow.png)|Loads the expression from the specified flow context variable.|
|![msg](img/input_type_msg.png)|Retrieves the expression from the specified property of the input message (controller node only).|
|![expression](img/input_type_expression.png)|The expression can be directly specified.|

Using context variables and message properties for expressions enables you to define common filters that you can re-use across multiple nodes.

Within the JSONata expression, you can access all fields of the raw data coming from the Sony audio device.

| Property| Type   | Description                                                                                 |
|---------|--------|---------------------------------------------------------------------------------------------|
|`service`| String | The API service name                                                                        |
|`method` | String | The API method name                                                                         |
|`version`| String | The API version number                                                                      |
|`payload`| Object | The result data of the response (controller node) / parameters of the event (receiver node) |

Please note that although the Audio Control API sends the result data / parameters encapsulated in an array, this is not the case for the `payload` property as the node automatically decapsulates that information. For reponses/events that do not contain result data / parameters, `payload` is `null`.

Additionally the host name / IP address of the device can be accessed through the expression variable `$host`. Whatever result the expression evaluates to is stored as `msg.payload` of the filtered output message. In order to prevent sending an output message (e.g., in case the filter doesn't match), the expression must evaluate to either `undefined` or `null`.

#### Examples

```javascript
/* extract status of being powered from a response to getPowerStatus or a power status event */
((method = "getPowerStatus") or (method = "notifyPowerStatus") ? (
    (payload.status = "active")) : null
```

```javascript
/* extract volume from a response to getVolumeInformation */
(method = "getVolumeInformation") ? (
    payload[0].volume) : null
```
