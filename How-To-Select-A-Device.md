The Dentsply Sirona Modality API provides access to several different types of Intraoral Sensors. All connected interfaces, whether or not it has a sensor connected, are returned by the `Get All Devices` API. In a clinical practice, it is common that the practitioner would only have a single sensor connected, but developers should not assume that this is the case. Therefore, the design of your application should consider how you will display currently connected sensors and how you will let the practitioner select a sensor to use for an acquisition.

___
**Note for CDR DICOM SDK Users**
Users of the CDR DICOM SDK may recall that device selection was performed by a CDR software component. The SDK exposed a Settings dialog that allowed the user to select the kind of intraoral sensor they wanted to use. With this API, the device selection must now be implemented by your application.
___

## Discovering Sensors and Interfaces
Use the `Get All Devices` API to retrieve a list of currently connected interfaces (i.e., devices). This list is only valid at the time the API call was issued. If the user disconnects a device or connects a new one, you must call `Get All Devices` again to retrieve an updated list. To simplify the process of updating connected devices, developers should consider using the `Subscribe to Device Events` API. This subscription will notify you of changes to the currently connected set of interfaces.

## Display Sensors and Interfaces
Whether you are showing a list of devices or working with a single device to acquire an image, you should provide a visual indication to the user of the sensor and the connected interface. The `DeviceInfo` object contains all the information you need for this. The two most useful properties are `name` and `iconUrl`.

The `name` property of `DeviceInfo` will typically contain the model of the connected interface. However, when a sensor is connected, the `name` may be updated to reflect the model of the sensor and the sensor serial number. Since this is handled by the service, you simply need to display the `name` property to identify the connected interface and/or sensor.

The `iconUrl` property of `DeviceInfo` contains a url for an image that can be displayed in your application that provides a visual representation of the connected interface and/or sensor. Similar to the `name` property, this icon is updated by the service when a sensor is connected.

It is recommended that your application display the icon and name to the user when displaying a list, allowing the user to select a sensor or simply as visual feedback for the sensor currently in use.

## Changing Sensors
The practitioner may disconnect a sensor and connect a different sensor to the interface you are currently using in an acquisition session. The service handles this change and you don't need to do anything specific to support this feature. However, you may widh to update the visual indication of the current sensor. Use the `Subscribe to Device Events` API to be notified of these changes and simply update the icon and/or name in your visual indicator.

## Changing Interfaces
It is also possible for a practioner to switch interfaces while taking images. This is not common, but you should consider supporting this feature as it provides a better user experience. Switching interfaces (i.e., devices) for an acquisition session is not supported automatically. You must take action to inform the service that the user wishes to change devices. To change a device, use the `Update Acquisition Session` API with the `deviceId` that you wish to start using. 

In order to support the selection of a new device, you can use the `Get All Devices` in conjunction with the `Subscribe to Device Events` to maintain a current list of connected sensors.

## Sidexis
How does Dentsply Sirona support the use of multiple devices in the Sidexis imaging software?

Sidexis software uses the `Get All Devices` and the `Subscribe to Device Events` to maintain a current list of connected sensors. When starting an Acquisition Session, Sidexis attempts to use the same device that was previously used for an acquisition. If that device is not available, it chooses the first available device.

While the user is in process of acquiring images, a dropdown list is available at all times that shows the current sensor and a list of currently connected sensors. The dropdown list uses the `name` and `iconUrl` properties to display an icon and text for the sensor. At any time, the user may switch devices using this control.

In addition to the manual selection of a device, Sidexis software automatically switches devices when a USB interface is connected while in an acquisition session. To implement this feature, Sidexis uses the `Subscribe to Device Events` API to look for devices that are connected during the session. If a newly added device is a USB based device (`interfaceType` is 'usb'), then Sidexis automatically switches to this device without user intervention.