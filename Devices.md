# Devices
This category refers to  one or more devices that are managed by the modality service. Each device represents the combination of a control unit (for example, a USB remote or WiFi interface) and an optionally connected and interchangeable sensor (for example, a Schick or Xios sensor). When we say *optionally* we mean that the sensor can be changed for another sensor without the need for the modality to describe a different device.

The following methods, listed  and described below, provide extended information on the connected device, its status and availability.

## Get All Devices

`GET /devices`

### Description

Returns a summary list of the devices that this service currently provides, including their availability.

### Authorization

`BasicAuth`

### Response

Success code: 200

Response schema: application/json

#### Body
 
| Name           | Type                  | Description                              |
| --------       | --------              | ---------------------------------------- |
| `deviceId`     | string                | Unique id of the device                  |
| `name`         | string                | Descriptive name of the device           |
| `iconUrl`      | string                | Url for an icon representing the device  |
| `hasSensor`    | boolean               | Flag indicating if a sensor is connected to this device  |
| `status`       | string (DeviceStatus) | Describes the status of the device. Enum: <ul><li>`Available` - device is available for an acquisition <li>`InUse` - device is currently being used for an acquisition <li>`Unavailable` - device is not available at this time <li>`Error` - device encountered an unspecified error.</ul> The current status must be `Available` in order to use it for an acquisition. If the device status returns `InUse`, it indicates that the device is currently being used for an acquisition.       |

#### Example

```
[
  {
    "deviceId": -987654321,
    "name": "Schick 33: 213402981",
    "iconUrl": "string",
    "hasSensor": "true",
    "status": "Available"
  }
]
```

## Subscribe to Device Events <a name="SubscribeToDeviceEvents"></a>

```
GET /devices/subscribe
```

Subscribe to changes in the Device list using Server Sent Events (EventSource). The API service will send this event when a device is added, removed or changed. The event data consists of a `DeviceSummary` object indicating the device that changed. API consumers can update their own list accordingly, or retrieve an updated list of devices using the `GET /devices` method.

### Authorization

`BasicAuth`

### Response

Success code: 200 Subscription started

Response schema: text/event-stream

#### Body

| Name           | Type        | Description                                       |
| --------       | --------    | ---------------------------------------           |
| `data`         | object      | Describes changes in connected devices.           |
| >`added`       | object <a href="#DeviceInfo">(DeviceSummary)</a> | Detailed information about an intraoral device (sensor interface) that was just added.      |
| >`removed`     | object <a href="#DeviceInfo">(DeviceSummary)</a> | Detailed information about an intraoral device (sensor interface)  that was just removed.    |
| >`changed`     | object <a href="#DeviceInfo">(DeviceSummary)</a> | Detailed information about an intraoral device (sensor interface)  that was changed.         |

## Get Device Information <a name="GetDeviceInformation"></a>

`GET /devices/{deviceId}`

Returns information about the connected device.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `deviceId`     | string      |  Yes             | The id of the device      |

### Response

Success code: 200

Response schema: application/json

#### Body

| Name               | Type                  | Description                              |
| --------           | --------              | ---------------------------------------- |
| `deviceId`         | string                | Unique id of the device                  |
| `name`             | string                | Descriptive name of the device           |
| `iconUrl`          | string                | Url for an icon representing the device  |
| `hasSensor`        | boolean               | Flag indicating if a sensor is connected to this device          |
| `status`           | string (DeviceStatus) | Describes the status of the device. Enum: <ul><li>`Available` - device is available for an acquisition <li>`InUse` - device is currently being used for an acquisition <li>`Unavailable` - device is not available at this time <li>`Error` - device encountered an unspecified error.</ul>       |
| `interfaceType`    | string                | Interface that connects the device to the system               |
| `modelName`        | string                | Manufacturer's model name of the device  |
| `serialNumber`     | string                | Serial number of the device              |
| `version`          | string                | Version of software running in the device|
| `battery`          | object <a href="#BatteryInfo">(BatteryInfo)</a>  | Current battery status (if applicable). |

#### Example

```
{
  "deviceId": -987654321,
  "name": "Schick 33: 213402981",
  "iconUrl": "http://example.com/api/devices/-987654321/icon.png",
  "hasSensor": "true",
  "status": "Available",
  "interfaceType": "usb",
  "modelName": "Schick AE USB Interface",
  "serialNumber": "34-05921813233",
  "version": 1.2,
  "battery": {
    "hasBattery": true,
    "percentRemaining": 78,
    "level": "Good"
  }
}
```

## Get Sensor Information

`GET /devices/{deviceId}/sensor`

Returns extended information about the connected sensor. An empty response indicates that no sensor is connected.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `deviceId`     | string      |  Yes             | The id of the device      |

### Response

Success code: 200

Response schema: application/json

#### Body

| Name            | Type     | Description                              |
| --------        | -------- | ---------------------------------------- |
| `modelName`     | string   | Manufacturer's model name of the sensor  |
| `serialNumber`  | string   | Sensor serial number                     |
| `brand`         | string   | Sensor branding information              |
| `family`        | string   | Sensor product family                    |
| `size`          | number   | Sensor size (0, 1, or 2)                 |
| `width`         | number   | Sensor width  (in pixels)                |
| `height`        | number   | Sensor height (in pixels)                |
| `supportsBinning`  | boolean   | Flag indicating if the sensor supports Binning (see `AcquisitionInfo`)           |
| `version`       | string   | Version of software running in the sensor|

#### Example

```
{
  "modelName": "Schick 33",
  "serialNumber": 213402981,
  "brand": "Schick",
  "family": "Synergy",
  "size": 2,
  "width": 2400,
  "height": 1708,
  "supportsBinning": true,
  "version": 0.15
}
```

## Models
To reduce the repetition of long descriptions in the documentation, complex objects are collected in this section.  

### <a name="DeviceInfo"></a> DeviceInfo

| Name            | Type                  | Description                          |
| --------        | --------              | ------------------------------------ |
| `deviceInfo`                            | object (DeviceInfo)   | Detailed information about an intraoral device (sensor interface)  |
| >`deviceId`     | string                | Unique id of the device                  |
| >`name`         | string                | Descriptive name of the device           |
| >`iconUrl`      | string                | Url for an icon representing the device  |
| >`hasSensor`    | boolean               | Flag indicating if a sensor is connected to this device       |
| >`status`       | string (DeviceStatus) | Describes the status of the device. Enum: <ul><li>`Available` - device is available for an acquisition <li>`InUse` - device is currently being used for an acquisition <li>`Unavailable` - device is not available at this time <li>`Error` - device encountered an unspecified error.</ul>The current status must be `Available` in order to use it for an acquisition. If the device status returns `InUse`, it indicates that the device is currently being used for an acquisition.              |
| >`interfaceType` | string                | The interface used to connect the device to the system. For example, a USB device may report *usb*, while a network-based device may report *network*.  |   
| >`modelName`     | string                | Manufacturer's model name of the device   |    
| >`serialNumber`  | string                | Serial number of the device               | 
| >`version`       | string                | Version of software running in the device | 
| >`battery`       | object (BatteryInfo)  | Contains information about the current state of the battery in the device, if applicable. | The interface used to connect the device to the system. For example, a USB device may report *usb*, while a network-based device may report *network*.
| >>`hasBattery`           | boolean       | Flag indicating if the device is battery powered            | 
| >>`percentRemaining`     | number        | A number in the range 0-100 indicating the percentage of battery power remaining | 
| >>`level`        | string                | A coarse description of the battery power level that may be used to update a color scheme in the user interface. The following battery status conditions are available. Enum: <ul><li> `Low` - battery level is low and should be recharged <li> `Good` - battery level is sufficient <li> `Full` - battery was recently recharged. </ul>| 

Back to <a href="#SubscribeToDeviceEvents">Subscribe to Device Events</a>


### <a name="BatteryInfo"></a> BatteryInfo

| Name               | Type                  | Description                                               |
| --------           | --------              | ---------------------------------------                   |
| `battery`          | object (BatteryInfo)  | Current battery status (if applicable)                    |
| >`hasbattery`      | boolean               | Flag indicating if the device is battery-powered          |
| >`percentRemaining`| number (float)        | Number in the range 0-100 indicating the percentage of battery power remaining |
| >>`level`        | string                | A coarse description of the battery power level that may be used to update a color scheme in the user interface. Enum: <ul><li> `Low` - battery level is low and should be recharged <li> `Good` - battery level is sufficient <li> `Full` - battery was recently recharged. </ul>| 

Back to <a href="#GetDeviceInformation">Get Device Information</a>
