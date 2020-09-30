# Devices
This category refers to  one or more devices that are managed by the modality service. Each device represents the combination of a control unit (for example, a USB remote or WiFi interface) and an optionally connected and interchangeable sensor (for example, a Schick or Xios sensor). When we say *optionally* we mean that the sensor can be changed for another sensor without the need for the modality to describe a different device.

In most use cases, the modality service may only need to expose a single device. Even a network device like the Schick WiFi can implement the service and expose itself as the one and only device. In another scenario, several devices may be managed by the service. For example, a PC workstation can have more than one USB remote connected and each USB remote would be exposed.

The following methods, listed  and described below, provide extended information on the connected device, its status and availability.

## Get All Devices

`GET /devices`

### Description

This method returns a summary list of the devices that this service currently provides, including their availability.

### Authorization

`BasicAuth`

### Response

Success code: 200

Response schema: application/json

#### Body

Returns a summary list of the devices that this service currently provides.

#### Parameters
 
| Name           | Type                  | Description                              |
| --------       | --------              | ---------------------------------------- |
| `deviceId`     | string                | Unique id of the device                  |
| `name`         | string                | Descriptive name of the device           |
| `iconUrl`      | string                | Url for an icon representing the device  |
| `hasSensor`    | boolean               | Flag indicating if a sensor is connected to this device  |
| `status`       | string (DeviceStatus) | Describes the status of the device *(for additional details, please refer to  the list following this table.)*       |

Device `status` can be indicated by the following:

* `Available` - Device is available for an acquisition
* `InUse` - Device is currently being used for an acquisition
* `Unavailable` - Device is not available at this time
* `Error` - Device encountered an unspecified error

The current status must be `Available` in order to use it for an acquisition. If the device status returns `InUse`, it indicates that the device is currently being used for an acquisition.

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


## Subscribe to Device Events

```
GET /devices/subscribe
```

Subscribe to changes in the Device list using Server Sent Events (EventSource). The API service will send this event when a device is added, removed or changed. The event data consists of a `DeviceSummary` object indicating the device that changed. API consumers can update their own list accordingly, or retrieve an updated list of devices using the `GET /devices` method.

### Authorization

`BasicAuth`

### Response

Success code: 200 Subscription started

Error code: 404 Session not found

Response schema: text/event-stream

#### Body  

| Name           | Type        | Description                                       |
| --------       | --------    | ---------------------------------------           |
| `data`         | object      | Describes changes in connected devices            |
| >`added`       | object (DeviceSummary) | Summary information about a device     |
| >`removed`     | object (DeviceSummary) | Summary information about a device     |
| >`changed`     | object (DeviceSummary) | Summary information about a device     |

## Get Device Information

`GET /devices/{deviceId}`

This method returns information about the connected device.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `deviceId`     | string      |  Yes             | The id of the device      |

### Response

Success code: 200

Response schema: application/json

#### Parameters

| Name               | Type                  | Description                              |
| --------           | --------              | ---------------------------------------- |
| `deviceId`         | string                | Unique id of the device                  |
| `name`             | string                | Descriptive name of the device           |
| `iconUrl`          | string                | Url for an icon representing the device  |
| `hasSensor`        | boolean               | Flag indicating if a sensor is connected to this device          |
| `status`          | string (DeviceStatus) | Describes the status of the device. Device `status` can be indicated by the following: `Available` - device is available for an acquisition;  `InUse` - device is currently being used for an acquisition; `Unavailable` - device is not available at this time, and `Error` - device encountered an unspecified error                |
| `interfaceType`    | string                | Interface that connects the device to the system               |
| `modelName`        | string                | Manufacturer's model name of the device  |
| `serialNumber`     | string                | Serial number of the device              |
| `version`          | string                | Version of software running in the device|
| `battery`          | object (BatteryInfo)  | Current battery status (if applicable)   |
| >`hasbattery`      | boolean               | Flag indicating if the device is battery-powered              |
| >`percentRemaining`| number (float)        | Number in the range 0-100 indicating the percentage of battery power remaining |
| >`level`           | string                | Coarse description of the battery power level. May be used to update a color scheme in the user interface.   |
| >>`Low`            | enum                  | Battery level is low and should be recharged            |
| >>`Good`           | enum                  | Battery level is sufficient              |
| >>`Full`           | enum                  | Battery was recharged recently     |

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

This method returns extended information about the connected sensor. An empty response indicates that no sensor is connected.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `deviceId`     | string      |  Yes             | The id of the device      |

### Response

Success code: 200

Response schema: application/json

#### Parameters

| Name            | Type     | Description                              |
| --------        | -------- | ---------------------------------------- |
| `modelName`     | string   | Manufacturer's model name of the sensor  |
| `serialNumber`  | string   | Sensor serial number                     |
| `brand`         | string   | Sensor branding information              |
| `family`        | string   | Sensor product family                    |
| `size`          | number   | Sensor size (0, 1, or 2)                 |
| `width`         | number   | Sensor width  (in pixels)                |
| `height`        | number   | Sensor height (in pixels)                |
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
  "version": 0.15
}
```
