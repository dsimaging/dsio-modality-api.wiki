# Hot-swapping sensors and USB interfaces during an acquisition session 

In general a user should be able to change the USB Interface   and/or the sensor at any point in the acquisition flow. 

## Hot-swapping Sensors
The practitioner may disconnect a sensor and connect a different sensor to the interface you are currently using in an acquisition session. The service handles this change and you don't need to do anything specific to support this feature. However, you may wish to update the visual indication of the current sensor. Use the Subscribe to Device Events API to be notified of these changes and simply update the icon and/or name in your visual indicator.

## Hot-swapping Interfaces

It is also possible for a practioner to switch interfaces while taking images. This is not common, but you should consider supporting this feature as it provides a better user experience. Switching interfaces (i.e., devices) for an acquisition session is not supported automatically. You must take action to inform the service that the user wishes to change devices. To change a device, use the Update Acquisition Session API with the deviceId that you wish to start using.

In order to support the selection of a new device, you can use the Get All Devices in conjunction with the Subscribe to Device Events to maintain a current list of connected sensors.
