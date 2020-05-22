Notifies an event from a Sony audio device via the Sony Audio Control API. The node listens for notifications and provides the event data upon reception. The service to listen to can be set via the node's configuration page.

![Receiver Node](https://github.com/jensrossbach/node-red-contrib-sony-audio/blob/master/images/receiver_node.png)

# Configuration
On the configuration page, you can configure various settings of the node. Optionally enter a name to be displayed - if omitted, "receiver: _service_" will be shown as name. Next you must select the Sony audio device to listen to. The following two checkboxes control which outputs will be provided by the node. The _Filters_ checkbox enables or disables the group of filter output ports and the _Event_ checkbox enables or disables the event output port. See chapter [Outputs](#outputs) below for more information.

![General Settings](https://github.com/jensrossbach/node-red-contrib-sony-audio/blob/master/images/receiver_settings1.png)

The next dropdown box selects the service to bind to. Depending on the selected service, different checkboxes for the available events appear. Each checkbox allows to subscribe to the corresponding notification.

![Service & Notification Settings](https://github.com/jensrossbach/node-red-contrib-sony-audio/blob/master/images/receiver_settings2.png)

If the filter output ports are enabled, filters for post processing the notification from the device can be configured in the last section. See [Filters](https://github.com/jensrossbach/node-red-contrib-sony-audio/wiki/Filters) chapter for more information on how to setup the filters.

# Input
The node has no input ports.

# Outputs
The node provides a variable number of output ports depending on the configuration. There is one output port for the raw event data as well as a variable number of outputs depending on the filter configuration. Any errors occurring in the node can be handled using a catch node.

## Filters
If enabled, the filter output ports provide filtered result data according to the configured filters. The number of filter output ports is determined by the number of filters whereat each filter gets a dedicated output assigned. When there is an event from the device arriving and a filter matches (i.e. it can handle the method of the notification), it will process the event and send a message with filtered data on its dedicated output. If multiple filters match the event, there will be multiple output messages sent. The filtered data is contained in the `msg.payload` of the output messages, see [Filters](https://github.com/jensrossbach/node-red-contrib-sony-audio/wiki/Filters) chapter for a description of the message format.

## Event
If enabled, the event output port provides the raw / low-level event data as sent by the Audio Control API upon notification. The message has the following format:

```javascript
{
    "service": "string",  // the API service of the event
    "method":  "string",  // the API method of the event
    "version": "string",  // the API version of the event
    "payload":
    {
        ...  // the event data
    }
}
```