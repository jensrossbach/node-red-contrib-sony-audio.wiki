> **⚠️ Note**<br>
> You are currently viewing the documentation for version 1.x of Node-RED Sony Audio. If you are looking for the documentation of the latest release, please look [here](https://github.com/jensrossbach/node-red-sony-audio/wiki).

Notifies an event from a Sony audio device via the Sony Audio Control API. The node listens for notifications and provides the event data upon reception. The service to listen to can be set via the node's configuration page.

![Receiver Node](img/receiver_node.png)

# Configuration
On the configuration page, you can configure various settings of the node. Optionally enter a name to be displayed - if omitted, "receiver: _service_" will be shown as name. Next you must select the Sony audio device to listen to.

In the topic field, you can enter a topic which will be included in the output messages. If left blank, no topic will be added to the output messages. The topic can contain placeholders in the form `{{placeholder}}` to insert variable content. The following placeholders are supported:

| Placeholder | Description                              |
|-------------|------------------------------------------|
| `device`    | The name of the device node              |
| `receiver`  | The name of this node                    |
| `host`      | The host name / IP address of the device |
| `service`   | The API service name                     |
| `method`    | The API method name                      |
| `version`   | The API version number                   |

The following two checkboxes control which outputs will be provided by the node. The _Filters_ checkbox enables or disables the group of filter output ports and the _Event_ checkbox enables or disables the event output port. See chapter [Outputs](#outputs) below for more information.

![General Settings](img/receiver_settings1.png)

The next dropdown box selects the service to bind to. Depending on the selected service, different checkboxes for the available events appear. Each checkbox allows to subscribe to the corresponding notification.

![Service & Notification Settings](img/receiver_settings2.png)

If the filter output ports are enabled, filters for post processing the notification from the device can be configured in the last section. See [Filters](https://github.com/jensrossbach/node-red-contrib-sony-audio/wiki/Filters) chapter for more information on how to setup the filters.

# Input
The node has no input ports.

# Outputs
The node provides a variable number of output ports depending on the configuration. There is one output port for the raw event data as well as a variable number of outputs depending on the filter configuration. Any errors occurring in the node can be handled using a catch node.

## Filters
If enabled, the filter output ports provide filtered result data according to the configured filters. The number of filter output ports is determined by the number of filters whereat each filter gets a dedicated output assigned. When there is an event from the device arriving and a filter matches (i.e. it can handle the method of the notification), it will process the event and send a message with filtered data on its dedicated output. If multiple filters match the event, there will be multiple output messages sent.

The filtered data is contained in the `msg.payload` property of the output messages, see [Filters](https://github.com/jensrossbach/node-red-contrib-sony-audio/wiki/Filters) chapter for a description of the message format. If a topic has been specified in the configuration, the output messages contain a `msg.topic` property with placeholders being substituted by dynamic content.

## Event
If enabled, the event output port provides the raw / low-level event data as sent by the Audio Control API upon notification. The message has the following format:

| Property      | Type   | Description                      |
|---------------|--------|----------------------------------|
| `msg.topic`   | String | The topic from the configuration |
| `msg.service` | String | The API service name             |
| `msg.method`  | String | The API method name              |
| `msg.version` | String | The API version number           |
| `msg.payload` | Object | The parameters of the event      |

Please note that although the Audio Control API sends the parameters encapsulated in an array, this is not the case for the `msg.payload` property as the node automatically decapsulates that information. For events that do not contain parameters, `msg.payload` is `null`.
