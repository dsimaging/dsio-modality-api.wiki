# Acquisition
This category is concerned with managing patient exposures. To start acquiring images with a device, first create an `AcquisitionSession`, which will yield a valid session ID. 

This is an example of a request:

```
{
  "deviceId": -987654321,
  "clientName": "OP4 Workstation"
}
```

This is an example of a response:

```
{
  "sessionId": "be362e71-9c18-4f3c-a9ab-d536d7a8b4fd",
  "deviceId": -987654321,
  "clientName": "OP4 Workstation"
}
```

*Please keep in mind that most acquisition calls start with a path that includes the session ID, as shown in the form: `acquisition/{deviceId}/{sessionId}`.*

A Get Devices call produces the following sample response, indicating that a detected sensor can be used (is `Available`) for acquisition:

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

To determine the exposure readiness of the sensor, call `Update Acquisition Information` with the enable property of `AcquisitionInfo` set to true and wait for the `AcquisitionStatus` flag to indicate that the sensor is ready. 

It will also be necessary to provide rotation information, in degrees, of how the sensor is oriented in the patient's mouth. Here are a few examples:


| Rotation (in degrees) | Sensor Orientation | 
| -------- | ---------------------------------------------------------------- | 
| 0        | Anterior PA of the patient's maxilla                             | 
| 90       | Bitewing on the patient's left side                              | 
| 180      | Anterior PA of the patient's mandible *(sensor is upside down)*  | 
| 270      | Bitewing on the patient's right side                             | 


Other information is supplied when calling the `Update Acquisition Information` method. This includes:

* Combining pixels to render an image of smaller file size but with lower resolution (`binning`) 
* Applying a contrast-optimizing map (`applyLut`) to the image.

*Please note that not all sensors support binning so that value may be disregarded if unsupported.*

This is an example of a response:

```
{
  "enable": true,
  "rotation": 90,
  "binning": "Unbinned",
  "applyLut": true
}
```