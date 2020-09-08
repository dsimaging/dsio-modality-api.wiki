# Devices
This category refers to  one or more devices that are managed by the modality service. Each device represents the combination of a control unit (for example, a USB remote or WiFi interface) and an optionally connected and interchangeable sensor (for example, a Schick or Xios sensor). When we say *optionally* we mean that the sensor can be changed for another sensor without the need for the modality to describe a different device.

In most use cases, the modality service may only need to expose a single device. Even a network device like the Schick WiFi can implement the service and expose itself as the one and only device. In another scenario, several devices may be managed by the service. For example, a PC workstation can have more than one USB remote connected and each USB remote would be exposed.

The following methods, listed  and described below, provide extended information on the connected device, its status, and availability.

## Get All Devices

**`GET /devices`**

This method returns a summary list of the devices that this service currently provides, including their availability.

The following table describes the properties regarding device status.

| Property | Description | 
| -------- | ---------------------------------------------------------------- | 
| `Available`       | Device is available for an acquisition                    | 
| `InUse`           | Device is currently being used for an acquisition         | 
| `Unavailable`     | Device is not available at this time                      | 
| `Error`           | Device encountered an unspecified error                   | 

This is an example of a response:

```
[
  {
    "deviceId": -987654321,
    "name": "Schick 33: 213402981",
    "iconUrl": "string",
    "status": "Available"
  }
]
```

## Get Device Information

**`GET /devices/{deviceId} `**

This method returns information about the connected device.

This is an example of a response:

```
{
  "deviceId": -987654321,
  "name": "Schick 33: 213402981",
  "iconUrl": "http://example.com/api/devices/-987654321/icon.png",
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

**`GET /devices/{deviceId}/sensor`**

This method returns extended information about the connected sensor.

The following table describes the properties regarding sensor information.

| Property | Description | 
| -------- | ---------------------------------------------------------------- | 
| `modelName`        | Manufacturer's model name of the sensor                  | 
| `serialNumber`     | Sensor serial number                                     | 
| `brand`            | Sensor branding information                              | 
| `family`           | Sensor product family                                    | 
| `size`             | Sensor size (0, 1, or2)                                  | 
| `width`            | Sensor width  (in pixels)                                | 
| `height`           | Sensor height (in pixels)                                | 
| `version`          | Sensor operational software version                      | 

This is an example of a response:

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
