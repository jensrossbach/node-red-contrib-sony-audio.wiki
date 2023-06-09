> **⚠️ Note**<br>
> You are currently viewing the documentation for version 1.x of Node-RED Sony Audio. If you are looking for the documentation of the latest release, please look [here](https://github.com/jensrossbach/node-red-sony-audio/wiki).

The configuration node stores the network address of your Sony audio device. You have to specify a host name (or IP address) and the port (by default, port 10000 is used). Alternatively you can start a device discovery to search for Sony audio devices in the local network. Press the refresh button on the right side of the discovery dropdown box to start or repeat device discovery. After devices have been found, their IP address, port and friendly name can be taken over into the configuration by selecting an appropriate entry in the dropdown box.

![Device Settings](img/device_settings1.png)

### Recovery
For each service running on the device, a permanent connection is established if there is at least one receiver node existing which listens to the service. If the connection gets lost, e.g., in case of a network outage or if the device is fully powered off, a recovery mechanism is started. By default, this mechanism tries to reconnect every five seconds for a maximum of five times, before it gives up. This means the device must be reachable again within 25 seconds. In order to cover longer outage times, an extended recovery mechanism can be activated by selecting the option _Extended recovery on connection loss_.

![Extended Recovery](img/device_settings2.png)

The extended recovery does not replace the default recovery but instead starts after the default recovery finished (gave up). In extended recovery, no errors are emitted anymore in case of failed reconnection attempts. The following attributes can be configured:

#### Retries
Specifies the maximum number of retries before extended recovery is stopped. An infinite recovery can be configured by setting the value to 0.

#### Retry Delay
Specifies the delay in seconds between a failed reconnection and the next retry.
