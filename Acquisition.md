# Acquisition
This category is concerned with managing patient exposures. To start acquiring images with a device, first create an `AcquisitionSession`, which will yield a valid session ID, and then select an `Available` device. Keep in mind that most acquisition calls start with a path that includes the session ID, as shown in the form: `acquisition/{deviceId}/{sessionId}`.

To determine the exposure readiness of the sensor, call `Update Acquisition Information` with the enable property of `AcquisitionInfo` set to true and wait for the `AcquisitionStatus` flag to indicate that the sensor is ready. 

It will also be necessary to supply rotation information, in degrees, of how the sensor is oriented in the patient's mouth. Here are a few examples:



| Rotation (in degrees) | Sensor Orientation | 
| -------- | ---------------------------------------------------------------- | 
| 0        | Anterior PA of the patient's maxilla                             | 
| 90       | Bitewing on the patient's left side                              | 
| 180      | Anterior PA of the patient's mandible *(sensor is upside down)*  | 
| 270      | Bitewing on the patient's right side                             | 

