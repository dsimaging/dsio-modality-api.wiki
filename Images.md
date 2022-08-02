This category is concerned with managing patient exposures. 

## Create Acquisition Session

```
POST /acquisition
```

This method creates an acquisition session using the supplied device. To start acquiring images with a device, create an `AcquisitionSession`, which will yield a valid session ID. When a session is created for a device, that device is marked as in use (Device Status changes to `InUse`). The session and the images associated with it persists until the session is deleted.

### Authorization

`BasicAuth`

### Request

Request body schema: application/json

#### Body

| Name               | Type        | Description                      |
| --------           | --------    | --------------------             |
| `deviceId`         | string      | Unique id of the device          |
| `clientname`       | string      | Client-provided string that identifies the client that created the session.                                        |
| `context`          | object      |  An arbitrary object that can be used to store custom information about an acquisition session.               |

#### Example

```
{
  "deviceId": -987654321,
  "clientName": "OP4 Workstation",
  "context": null 
}
```

### Responses

201 Session was successfully created

404 Device not found

409 Device is in use

500 Internal error

507 Not enough storage available

Response schema: application/json

#### Body

Contains the acquisition `sessionId` to be used for acquisition calls. 

Most acquisition calls start with a path that includes the `sessionId`, as shown in `acquisition/{sessionId}`.

| Name               | Type        | Description                              |
| --------           | --------    | ---------------------------------------- |
| `sessionId`        | string      | Unique id of the acquisition session     |
| `deviceId`         | string      | Unique id of the device                  |
| `clientname`       | string      | Client-provided string that identifies the client that created the session           |
| `createdOn`        | string      |  Timestamp indicating the time that the session was created.             |
| `context`          | object      |  An arbitrary object that can be used to store custom information about an acquisition session.                                     |

#### Example

```
{
  "sessionId": "be362e71-9c18-4f3c-a9ab-d536d7a8b4fd",
  "deviceId": -987654321,
  "clientName": "OP4 Workstation",
  "createdOn": "11-01-2020",
  "context": null 
}
```

## Get Acquisition Sessions

```
GET /acquisition
```

This method retrieves a list of `AcquisitionSession` objects created previously but have not been deleted yet. The query may be filtered for sessions containing a given device by using the optional `deviceId` parameter. If this parameter is supplied (i.e., `GET /acquisition?deviceId=0123456789`), the response will be an array containing exactly one `AcquisitionSession` or an empty array if no matching session is found.

### Authorization

`BasicAuth`

### Query Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `deviceId`     | string      |  No              | Optional id of a device that can be used to filter the results.          |

### Responses

200 Success code

Response schema: application/json

#### Body

An array of objects that contain acquisition session information.

| Name               | Type        | Description                              |
| --------           | --------    | ---------------------------------------- |
| `sessionId`        | string      | Unique id of the acquisition session     |
| `deviceId`         | string      | Unique id of the device                  |
| `clientname`       | string      | Client-provided string that identifies the client that created the session  |
| `createdOn`        | string      |  Timestamp indicating the time that the session was created.             |
| `context`          | object      |  An arbitrary object that can be used to store custom information about an acquisition session.               |

#### Example

```
[
  {
    "sessionId": "be362e71-9c18-4f3c-a9ab-d536d7a8b4fd",
    "deviceId": "bc91c079-dabe-0170-1c5e-6ee92b3f4a35",
    "clientName": "OP4 Workstation",
    "createdOn": "11-01-2020",
    "context": {}
  }
]
```

## Get Acquisition Session

```
GET /acquisition/{sessionId}
```

This method retrieves information about the acquisition session.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |

### Responses

200 Success code

404 Session not found

Response schema: application/json

#### Body

Contains acquisition session information.

| Name               | Type        | Description                              |
| --------           | --------    | ---------------------------------------- |
| `sessionId`        | string      | Unique id of the acquisition session     |
| `deviceId`         | string      | Unique id of the device                  |
| `clientname`       | string      | Client-provided string that identifies the client that created the session  |
| `createdOn`        | string      |  Timestamp indicating the time that the session was created.             |
| `context`          | object      |  An arbitrary object that can be used to store custom information about an acquisition session.                                     |

#### Example

```
{
  "sessionId": "be362e71-9c18-4f3c-a9ab-d536d7a8b4fd",
  "deviceId": -987654321,
  "createdOn": "11-01-2020",
  "clientName": "OP4 Workstation",
  "context": null
}
```

## Update Acquisition Session

```
PUT /acquisition/{sessionId}
```

This method updates an acquisition session and can be used to switch devices or to change the name of the client.

### Authorization

`BasicAuth`

### Request

Request body schema: application/json

#### Path Parameter

| Parameter      | Type        |  Required?       | Description           |
| --------       | --------    | -------------    | ----------------------|
| `sessionId`    | string      |  Yes             | The session id        |

#### Body   

| Name               | Type        | Description                              |
| --------           | --------    | ---------------------------------------- |
| `deviceId`         | string      | Unique id of the device                  |
| `clientname`       | string      | Client-provided string that identifies the client that created the session  |
| `context`          | object      |  An arbitrary object that can be used to store custom information about an acquisition session.                                     |

#### Example

```
{
  "deviceId": -987654321,
  "clientName": "OP4 Workstation"
  "context": null
}
```

### Responses

200 Session was successfully updated

404 Device not found

409 Device is in use

Response schema: application/json

#### Body  

| Name               | Type        | Description                              |
| --------           | --------    | ---------------------------------------- |
| `sessionId`        | string      | Unique id of the acquisition session     |
| `deviceId`         | string      | Unique id of the device                  |
| `clientname`       | string      | Client-provided string that identifies the client that created the session  |
| `createdOn`        | string      | Timestamp indicating the time that the session was created.             |
| `context`          | object      | An arbitrary object that can be used to store custom information about an acquisition session.                                     |

#### Example

```
{
  "sessionId": "be362e71-9c18-4f3c-a9ab-d536d7a8b4fd",
  "deviceId": -987654321,
  "clientName": "OP4 Workstation",
  "createdOn": "11-01-2020",
  "context": null
}
```

## Delete Acquisition Session

```
DELETE /acquisition/{sessionId}
```

At the end of image acquisition, and when all images are retrieved, make the device available again by deleting the `AcquisitionSession`. Deleting the session will delete all images associated with it.

### Authorization

`BasicAuth`

### Request

Request body schema: application/json

#### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |

### Responses

200 Successfully deleted session

404 Session not found

#### Body 

No data is returned.

## Get Acquisition Status

```
GET /acquisition/{sessionId}/status
```

This method returns the current status of an exposure. Wait for `AcquisitionStatus` to report whether the sensor is waiting for an exposure (`Ready`) or if an exposure has taken place. 

*Please note that the frequency of calls to `Get Acquisition Status` may result in some states being missed, although this is relatively unimportant as the `AcquisitionStatus` will update with new values when the exposure is completed.*

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |

### Responses

200 Success

404 Session not found

Response schema: application/json

#### Body  

| Name                  | Type        | Description                                  |
| --------              | --------    | ---------------------------------------      |
| `ready`               | boolean     | Indicates exposure readiness of the sensor. Use this property to update the user with information regarding exposure readiness.       |
| `state`               | string      | The state of the current exposure. Enum: <ul><li>`Error` - an error has occurred and acquisition is unavailable <li>`LowBattery` - device has insufficient power and must be recharged <li>`InsufficientStorage` - not enough storage is available for the next exposure <li>`NoHardware` - device is no longer detected or is no longer connected <li>`NoSensor` - no sensor is connected to the device <li>`Initializing` - device is initializing the sensor and preparing for an exposure <li>`NoAcquisitionInfo` - initial state in preparation for, and transition to, image exposure <li>`Ready` - device is ready for an exposure <li>`Reading` - an exposure occurred and the sensor is being read <li>`Processing` - device is processing image data received from the sensor <li>`Storing` - device is storing image data <li>`NewImage` - an exposure has just completed and a new image is available. </ul>
| `lastImageId`         | string  | The id of the most recent image acquired. This property will be updated when an image is acquired and the state transitions to `NewImage`.             |
| `totalImages`         | number | The total number of images acquired so far in this session. This property will be updated when an image is acquired and the state transitions to `NewImage`.          |

#### Example

```
{
  "ready": true,
  "state": "Ready",
  "lastImageId": "04d2b36f-3613-4c29-b130-923c93a6187f",
  "totalImages": 4
}
```

## Subscribe to Acquisition Status Events <a name="SubscribeToAcquisitionStatusEvents"></a>

```
GET /acquisition/{sessionId}/status/subscribe
```

This method offers an alternative to polling the device for exposure status by using Server Sent Events (EventSource). The API service will send status updates whenever the Acquisition state changes. By subscribing to exposure status, a client may react quickly to state transitions, making the application feel more responsive.

The service will send a periodic heartbeat message in order to keep the connection active. The frequency of the heartbeat can be controlled by the optional query parameter, heartbeat.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |

### Query Parameters

| Name           | Type        | Description                                       |
| --------       | --------    | ---------------------------------------           |
| `heartbeat`    | number      | An optional parameter specifying the desired heartbeat interval in ms from `[1000 .. 60000].` The default is `1000.` A value of `0` will disable the heartbeat.           |


### Responses

200 Subscription started

404 Session not found

Response schema: text/event-stream

#### Body  

| Name           | Type     | Description                                                                              |
| --------       | -------- | ---------------------------------------                                                  |
| `event`        | string   | Enum: <ul><li>`message` </ul>                           --or-- </br></br>   Enum: <ul><li>`heartbeat`  </ul>| 
| `data` &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp;   &nbsp;    | object &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | <a href="#AcquisitionStatus">AcquisitionStatus</a> (object)  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </br></br> --or-- </br></br>   Heartbeat (object) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp;  &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; |

##### If Service Sends Status Update During Acquisition:

| Name           | Type     | Description                                      |
| --------       | -------- | ---------------------------------------          |                                          
| `data`  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  | object <a href="#AcquisitionStatus">(AcquisitionStatus)</a> &nbsp; &nbsp; &nbsp; | Detailed information about changes in Acquisition status. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; |  

##### If Service Sends Heartbeat:

| Name          | Type       | Description                                     |
| --------      | ---------- | ---------------------------------------         |                        
| `heartbeatTimeout`  &nbsp;  &nbsp; | number  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | The heartbeat timeout interval in ms. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp;  &nbsp;  &nbsp; | 

#### Example

```
event: heartbeat
data: 
{ 
  "heartbeatTimeout": 1000 
}

event: message
data: 
{ 
  "ready": true, 
  "state": "Ready", 
  "lastImageId": "04d2b36f-3613-4c29-b130-923c93a6187f", 
  "totalImages": 4 
}
```

## Get Acquisition Information

```
GET /acquisition/{sessionId}/info
```

This method returns `acquisitionInfo` for the next exposure.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |

### Responses

200 Success

404 Session not found

Response schema: application/json

#### Body  

| Name            | Type        | Description                                  |
| --------        | --------    | -------------------------------------------- |
| `enable`        | boolean     | Enables or disables the current acquisition.  *Please note that a client may enable acquisition, but the device may not be ready or able to perform an acquisition (i.e., no sensor connected). See `AcquisitionStatus` to determine exposure readiness.*  |
| `rotation`      | number      | Amount in degrees that the sensor is rotated, starting   clockwise with the cable exiting south, as viewed from the X-ray source. Enum: <ul><li>`0` - Anterior PA of the patient's maxilla <li>`90` - Bitewing on the patient's left side <li>`180` - Anterior PA of the patient's mandible *(sensor is upside down)* <li>`270` - Bitewing on the patient's right side. </ul> A value of null indicates that no rotation would be applied (effectively, the same as `0`).|
| `binning`       | string      | Combines pixels for a smaller file size image at lower resolution. Enum: <ul><li>`Unbinned`</li><li>`Binned2x2`</li></ul> When `binning` is set to `Binned2x2` the sensor combines 4 pixels in a 2x2 neighborhood to create a single pixel. The resulting image is 1/4th the size of an `Unbinned` image, but with lower resolution. _Please note that acquiring images in either "binned" or "unbinned" mode is not a feature available for all sensors. Choosing these modes for sensors that do not support them will be ignored by the API._ <br><br>A value of null indicates that the sensor's default binning will be used.|
| `applyLut`      | boolean     | Flag to indicate if a dynamic gamma map should be applied to the image to optimize contrast. When this value is `true`, the image will be enhanced with a nonlinear map described by `LutInfo`. |
| `context`       | object      |  An arbitrary object that can be used to store custom information about an acquisition session. This data will be available in the `ImageInfo.acquisitionInfo` property of the resulting image.                    |

#### Example

```
{
  "enable": true,
  "rotation": 90,
  "binning": "Unbinned",
  "applyLut": true,
  "context": null
}
```

## Update Acquisition Information

```
PUT /acquisition/{sessionId}/info
```

This method enables image acquisition. `AcquisitionStatus` will report the state `NoAcquisitionInfo` if `AcquisitionInfo` has not been supplied.

### Authorization

`BasicAuth`

### Request

Request body schema: application/json

#### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |

#### Body

| Name             | Type        | Description                                  |
| --------         | --------    | -------------------------------------------- |
| `enable`         | boolean     | Enables or disables the current acquisition. *Please note that a client may enable acquisition, but the device may not be ready or able to perform an acquisition (i.e., no sensor connected). See `AcquisitionStatus` to determine exposure readiness.*   |
| `rotation` _(optional)_      | number      | _This property is optional and may be ignored unless required by the calling application._ It is the amount in degrees that the sensor is rotated, starting clockwise with the cable exiting south, as viewed from the X-ray source. Enum: <ul><li>`0` - Anterior PA of the patient's maxilla <li>`90` - Bitewing on the patient's left side <li>`180` - Anterior PA of the patient's mandible *(sensor is upside down)* <li>`270` - Bitewing on the patient's right side. </ul> If this property is not supplied, or is null, then the rotation will not be changed.|
| `binning` _(optional)_       | string      | Combines pixels for a smaller file size image at lower resolution. Enum: <ul><li>`Unbinned`</li><li>`Binned2x2`</li></ul> When `binning` is set to `Binned2x2` the sensor combines 4 pixels in a 2x2 neighborhood to create a single pixel. The resulting image is 1/4th the size of an `Unbinned` image, but with lower resolution. _Please note that acquiring images in either "binned" or "unbinned" mode is not a feature available for all sensors. Choosing these modes for sensors that do not support them will be ignored by the API._ <br><br>If this property is not supplied, or is null, then the binning mode will not be changed.|
| `applyLut`       | boolean     |Flag to indicate if a dynamic gamma map should be applied to the image to optimize contrast. When this value is `true`, the image will be enhanced with a nonlinear map described by `LutInfo`.  |
| `context`        | object      |  An arbitrary object that can be used to store custom information about an acquisition session. This data will be available in the `ImageInfo.acquisitionInfo` property of the resulting image.                    |

#### Example

```
{
  "enable": true,
  "rotation": 90,
  "binning": "Unbinned",
  "applyLut": true,
  "context": null
}
```

### Responses

200 Success

400 Bad Request - Invalid value for rotation

404 Session not found

423 Locked - AcquisitionInfo cannot be modified while reading an exposure

Response schema: application/json

#### Body  

| Name             | Type        | Description                                  |
| --------         | --------    | -------------------------------------------- |
| `enable`         | boolean     | Enables or disables the current acquisition. *Please note that a client may enable acquisition, but the device may not be ready or able to perform an acquisition (i.e., no sensor connected). See `AcquisitionStatus` to determine exposure readiness.*   |
| `rotation`       | number      | Amount in degrees that the sensor is rotated, starting   clockwise with the cable exiting south, as viewed from the X-ray source. Enum: <ul><li>`0` - Anterior PA of the patient's maxilla <li>`90` - Bitewing on the patient's left side <li>`180` - Anterior PA of the patient's mandible *(sensor is upside down)* <li>`270` - Bitewing on the patient's right side. </ul> |
| `binning`        | string      | Combines pixels for a smaller file size image at lower resolution.  When `binning` is set to `Binned2x2` the sensor combines 4 pixels in a 2x2 neighborhood to create a single pixel. The resulting image is 1/4th the size of an `Unbinned` image, but with lower resolution. _Please note that acquiring images in either "binned" or "unbinned" mode is not a feature available for all sensors. Choosing these modes for sensors that do not support them will be ignored by the API._|
| `applyLut`       | boolean     | Flag to indicate if a dynamic gamma map should be applied to the image to optimize contrast. When this value is `true`, the image will be enhanced with a nonlinear map described by `LutInfo`.  |
| `context`        | object      |  An arbitrary object that can be used to store custom information about an acquisition session. This data will be available in the `ImageInfo.acquisitionInfo` property of the resulting image.                    |

#### Example

```
{
  "enable": true,
  "rotation": 90,
  "binning": "Unbinned",
  "applyLut": true,
  "context": null
}
```

## Get All Images <a name="GetAllImages"></a>

```
GET /acquisition/{sessionId}/images
```
This method returns detailed information, as described below, for every image acquired during the session.

### Authorization

`BasicAuth`

### Path Parameter

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |

### Responses

200 Success

404 Session not found

Response schema: application/json

#### Body

An array that describes the acquired images where each image has the following properties.

| Name             | Type                     | Description                          |
| --------         | --------                 | ------------------------------------ |
| `id`             | string                   | Id of image                          |
| `createdOn`      | string                   | Timestamp indicating the time that the session was created.|
| `width`          | number (integer)         | Width of image in pixels             |
| `height`         | number (integer)         | Height of image in pixels|
| `bitsPerPixel`   | number (integer)         | Number of bits used to represent each pixel              |
| `bytesPerPixel`  | number (integer)         | Number of bytes required to store a pixel                    |
| `pixelSizeX`     | number (float)           | Horizontal length of a pixel in mm    |
| `pixelSizeY`     | number (float)           | Vertical length of a pixel in mm      |
| `previewUrl`     | string                   | Url of a preview (thumbnail) image. *(This image may be compressed and resized to a smaller dimension.)*         |
| `imageUrl`       | string                   | Url of the image. The image returned from this url will be represented as a standard uncompressed image format, such as, PNG or TIFF.            |
| `pixelHash`      | object <a href="#HashInfo">(HashInfo)</a>    | A hash used to verify the integrity of pixel data.  |
| `deviceInfo`     | object <a href="#DeviceInfo">(DeviceInfo)</a>| Detailed information about an intraoral device (sensor interface).  |
| `sensorInfo`     | object <a href="#SensorInfo">(SensorInfo)</a> | Detailed information about the sensor.             |
| `acquisitionInfo`| object <a href="#AcquisitionInfo">(AcquisitionInfo)</a> | Provides information regarding an acquisition. `AcquisitionInfo` must be provided prior to each exposure.             |
| `lutInfo`        | object <a href="#LutInfo">(LutInfo)</a>         | Describes the lookup table (LUT) mapping applied to an image.  Images acquired by this service may be mapped using a non-linear LUT in order to provide an image suitable for presentation *(please refer to the `applyLut` property of `AcquisitionInfo`)*.|
| `exposureInfo`    | object <a href="#ExposureInfo">(ExposureInfo)</a>   | Describes the quality of the exposure. If the value is higher than  optimal, the user could reduce the X-ray exposure to improve image quality. Likewise, if the value is lower than the optimal, the user could increase the X-ray exposure to improve image quality.    |

#### Example

```
[
  {
    "id": "160c98f9-d188-4118-94c4-697161fd5caf",
    "createdOn": "11-01-2020",
    "width": 2400,
    "height": 1708,
    "bitsPerPixel": 12,
    "bytesPerPixel": 2,
    "pixelSizeX": 0.015,
    "pixelSizeY": 0.015,
    "previewUrl": "http://example.com/api/acquisition/be362e71-9c18-4f3c-a9ab-d536d7a8b4fd/images/160c98f9-d188-4118-94c4-697161fd5caf/preview.jpg",
    "imageUrl": "http://example.com/api/acquisition/be362e71-9c18-4f3c-a9ab-d536d7a8b4fd/images/160c98f9-d188-4118-94c4-697161fd5caf/image.png",
    "pixelHash": {
      "alg": "MD5",
      "hash": "536c36b632ea8256a50ec6396d4e7ea3"
    },
    "deviceInfo": {
      "deviceId": -987654321,
      "name": "Schick 33: 213402981",
      "iconUrl": "http://example.com/api/devices/-987654321/icon.png",
      "hasSensor": true,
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
    },
    "sensorInfo": {
      "modelName": "Schick 33",
      "serialNumber": 213402981,
      "brand": "Schick",
      "family": "Supreme",
      "size": 2,
      "width": 2400,
      "height": 1708,
      "supportsBinning": true,
      "version": 0.15
    },
    "acquisitionInfo": {
      "enable": true,
      "rotation": 90,
      "binning": "Unbinned",
      "applyLut": true,
      "context": null
    },
    "lutInfo": {
      "gamma": 2.3,
      "slope": 65535,
      "offset": 0,
      "totalGrays": 4096,
      "minimumGray": 3612,
      "maximumGray": 418
    },
    "exposureInfo": {
      "min": -1,
      "max": 1,
      "low": -0.5,
      "high": 0.5,
      "optimum": 0,
      "value": -0.24723
    }
  }
]
```

## Get Image <a name="GetImage"></a>

```
GET /acquisition/{sessionId}/images/{imageId}
```

This method returns detailed information, as described below, for a specific image, using the `imageURL`.

### Authorization

`BasicAuth`

### Path Parameters

| Parameter      | Type        |  Required?       | Description               |
| --------       | --------    | -------------    | --------------------------|
| `sessionId`    | string      |  Yes             | The session id            |
| `imageId`      | string      |  Yes             | The image id              |

### Responses

200 Success

404 Session not found

Response schema: application/json

#### Body

Describes the image with the following properties.

| Name             | Type                     | Description                          |
| --------         | --------                 | ------------------------------------ |
| `id`             | string                   | Id of image                          |
| `createdOn`      | string                   |  Timestamp indicating the time that the session was created.
| `width`          | number (integer)         | Width of image in pixels             |
| `height`         | number (integer)         | Height of image in pixels|
| `bitsPerPixel`   | number (integer)         | Number of bits used to represent each pixel    |
| `bytesPerPixel`  | number (integer)         | Number of bytes required to store a pixel      |
| `pixelSizeX`     | number (float)           | Horizontal length of a pixel in mm    |
| `pixelSizeY`     | number (float)           | Vertical length of a pixel in mm      |
| `previewUrl`     | string                   | Url of a preview (thumbnail) image. *(This image may be compressed and resized to a smaller dimension.)*         |
| `imageUrl`       | string                   | Url of the image. The image returned from this url will be represented as a standard uncompressed image format, such as, PNG or TIFF.              |
| `pixelHash`      | object <a href="#HashInfo">(HashInfo)</a>    | A hash used to verify the integrity of pixel data.              |
| `deviceInfo`     | object <a href="#DeviceInfo">(DeviceInfo)</a>| Detailed information about an intraoral device (sensor interface).|
| `sensorInfo`     | object <a href="#SensorInfo">(SensorInfo)</a> | Detailed information about the sensor.    |
| `acquisitionInfo`| object <a href="#AcquisitionInfo">(AcquisitionInfo)</a> | Provides information regarding an acquisition. `AcquisitionInfo` must be provided prior to each exposure.             |
| `lutInfo`        | object <a href="#LutInfo">(LutInfo)</a>         | Describes the lookup table (LUT) mapping applied to an image.  Images acquired by this service may be mapped using a non-linear LUT in order to provide an image suitable for presentation *(please refer to the `applyLut` property of `AcquisitionInfo`)*.|
| `exposureInfo`   | object <a href="#ExposureInfo">(ExposureInfo)</a>   | Describes the quality of the exposure. If the value is higher than  optimal, the user could reduce the X-ray exposure to improve image quality. Likewise, if the value is lower than the optimal, the user could increase the X-ray exposure to improve image quality.    |


#### Example

```
{
  "id": "160c98f9-d188-4118-94c4-697161fd5caf",
  "createdOn": "11-01-2020",
  "width": 2400,
  "height": 1708,
  "bitsPerPixel": 12,
  "bytesPerPixel": 2,
  "pixelSizeX": 0.015,
  "pixelSizeY": 0.015,
  "previewUrl": "http://example.com/api/acquisition/be362e71-9c18-4f3c-a9ab-d536d7a8b4fd/images/160c98f9-d188-4118-94c4-697161fd5caf/preview.jpg",
  "imageUrl": "http://example.com/api/acquisition/be362e71-9c18-4f3c-a9ab-d536d7a8b4fd/images/160c98f9-d188-4118-94c4-697161fd5caf/image.png",
  "pixelHash": {
    "alg": "MD5",
    "hash": "536c36b632ea8256a50ec6396d4e7ea3"
  },
  "deviceInfo": {
    "deviceId": -987654321,
    "name": "Schick 33: 213402981",
    "iconUrl": "http://example.com/api/devices/-987654321/icon.png",
    "hasSensor": true,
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
  },
  "sensorInfo": {
    "modelName": "Schick 33",
    "serialNumber": 213402981,
    "brand": "Schick",
    "family": "Supreme",
    "size": 2,
    "width": 2400,
    "height": 1708,
    "supportsBinning": true,
    "version": 0.15
  },
  "acquisitionInfo": {
    "enable": true,
    "rotation": 90,
    "binning": "Unbinned",
    "applyLut": true,
    "context": null 
  },
  "lutInfo": {
    "gamma": 2.3,
    "slope": 65535,
    "offset": 0,
    "totalGrays": 4096,
    "minimumGray": 3612,
    "maximumGray": 418
  },
  "exposureInfo": {
    "min": -1,
    "max": 1,
    "low": -0.5,
    "high": 0.5,
    "optimum": 0,
    "value": -0.24723
  }
}
```
## Get Image Media<a name="GetImageMedia"></a>

```
GET /acquisition/{sensorId}/images/{imageId}/media
```

This method returns the media representing the specified image.

### Authorization

`BasicAuth`

### Path Parameters

| Parameter      | Type        |  Required?       | Description               |
| --------            | --------     | -------------    | --------------------------  |
| `sessionId`      | string       |  Yes               | The session id             |
| `imageId`        | string       |  Yes               | The image id               |

### Responses

200 Success

404 Session or image not found

Response schema: image/*

The body of a successful response will contain binary data in the format defined by the Content Type header (typically, image/png).

## Get Image Preview Media<a name="GetImagePreviewMedia"></a>

```
GET /acquisition/{sensorId}/images/{imageId}/preview
```

This method returns the media representing a thumbnail of the specified image.

### Authorization

`BasicAuth`

### Path Parameters

| Parameter      | Type        |  Required?       | Description               |
| --------            | --------     | -------------    | --------------------------  |
| `sessionId`      | string       |  Yes               | The session id             |
| `imageId`        | string       |  Yes               | The image id               |

### Responses

200 Success

404 Session or image not found

Response schema: image/*

The body of a successful response will contain binary data in the format defined by the Content Type header (typically, image/jpg).

## Models
To reduce the repetition of long descriptions in the documentation, complex objects are collected in this section. 

### <a name="AcquisitionStatus"></a> AcquisitionStatus 

| Name                   | Type        | Description                                  |
| --------               | --------    | ---------------------------------------      |
| `ready`               | boolean     | Indicates exposure readiness of the sensor. Use this property to update the user with information regarding exposure readiness.       |
| `state`               | string      | The state of the current exposure. Enum: <ul><li>`Error` - an error has occurred and acquisition is unavailable <li>`LowBattery` - device has insufficient power and must be recharged <li>`InsufficientStorage` - not enough storage is available for the next exposure <li>`NoHardware` - device is no longer detected or is no longer connected. <li>`NoSensor` - no sensor is connected to the device <li>`Initializing` - device is initializing the sensor and preparing for an exposure <li>`NoAcquisitionInfo` - initial state in preparation for, and transition to, image exposure <li>`Ready` - device is ready for an exposure <li>`Reading` - an exposure occurred and the sensor is being read <li>`Processing` - device is processing image data received from the sensor <li>`Storing` - device is storing image data <li>`NewImage` - an exposure has just completed and a new image is available. </ul>
| `lastImageId`         | string  | The id of the most recent image acquired. This property will be updated when an image is acquired and the state transitions to `NewImage`.              |
| `totalImages`         | number | The total number of images acquired so far in this session. This property will be updated when an image is acquired and the state transitions to `NewImage`.           |

Back to <a href="#SubscribeToAcquisitionStatusEvents">Subscribe to Acquisition Status Events</a>


### <a name="HashInfo"></a> HashInfo

 Name             | Type                    | Description                            |
| --------        | --------                | ------------------------------------   |
| `alg`           | string                  | Algorithm used to compute the hash. Two types of encryption functions are available. Enum: <ul><li>`MD5`<li>`SHA256`.</ul>    |
| `hash`          | string                  | The hash value                         |

Back to <a href="#GetAllImages">Get All Images</a> or to <a href="#GetImage">Get Image</a>

### <a name="DeviceInfo"></a> DeviceInfo

| Name            | Type                  | Description                          |
| --------        | --------              | ------------------------------------ |
| `deviceId`      | string                | Unique id of the device                  |
| `name`          | string                | Descriptive name of the device           |
| `iconUrl`       | string                | Url for an icon representing the device  |
| `hasSensor`     | boolean               | Flag indicating if a sensor is connected to this device       |
| `status`        | string (DeviceStatus) | Describes the status of the device. Enum: <ul><li>`Available` - device is available for an acquisition <li>`InUse` - device is currently being used for an acquisition <li>`Unavailable` - device is not available at this time <li>`Error` - device encountered an unspecified error.</ul>The current status must be `Available` in order to use it for an acquisition. If the device status returns `InUse`, it indicates that the device is currently being used for an acquisition.              |
| `interfaceType` | string                | The interface used to connect the device to the system. For example, a USB device may report *usb*, while a network-based device may report *network*. |   
| `modelName`     | string                | Manufacturer's model name of the device   |    
| `serialNumber`  | string                | Serial number of the device               | 
| `version`       | string                | Version of software running in the device | 
| `battery`       | object (BatteryInfo)  | Contains information about the current state of the battery in the device, if applicable. | The interface used to connect the device to the system. For example, a USB device may report *usb*, while a network-based device may report *network*.
| >`hasBattery`           | boolean       | Flag indicating if the device is battery powered            | 
| >`percentRemaining`     | number        | A number in the range 0-100 indicating the percentage of battery power remaining | 
| >`level`        | string                | A coarse description of the battery power level that may be used to update a color scheme in the user interface. The following battery status conditions are available. Enum: <ul><li> `Low` - battery level is low and should be recharged <li> `Good` - battery level is sufficient <li> `Full` - battery was recently recharged. </ul>| 

Back to <a href="#GetAllImages">Get All Images</a> or to <a href="#GetImage">Get Image</a>

### <a name="SensorInfo"></a> SensorInfo

| Name             | Type                     | Description                            |
| --------         | --------                 | ------------------------------------   |
| `modelName`     | string                   | Manufacturer's model name of the sensor|  
| `serialNumber`  | string                   | Serial number of the sensor|  
| `brand`         | string                   | Sensor branding information            |
| `family`        | string                   | Sensor product family                  |
| `size`          | number                   | Sensor size (0, 1, or 2)               |
| `width`         | number                   | Sensor width  (in pixels)              |
| `height`        | number                   | Sensor height (in pixels)              |
| `supportsBinning`| boolean                 | Flag indicating if the sensor supports Binning (see `AcquisitionInfo`) |
| `version`       | string     | Version of software running in the sensor            |

Back to <a href="#GetAllImages">Get All Images</a> or to <a href="#GetImage">Get Image</a>

### <a name="AcquisitionInfo"></a> AcquisitionInfo

| Name             | Type                     | Description                            |
| --------         | --------                 | ------------------------------------   |
| `enable`        | boolean    | Enables or disables the current acquisition. *Please note that a client may enable acquisition, but the device may not be ready or able to perform an acquisition (i.e., no sensor connected). See `AcquisitionStatus` to determine exposure readiness.*            |
| `rotation`       | number     | Amount in degrees that the sensor is rotated, starting   clockwise with the cable exiting south, as viewed from the X-ray source. Enum: <ul><li>`0` - Anterior PA of the patient's maxilla <li>`90` - Bitewing on the patient's left side <li>`180` - Anterior PA of the patient's mandible *(sensor is upside down)* <li>`270` - Bitewing on the patient's right side. </ul> |
| `binning`      | string      | The binning mode used to acquire the image. Enum: <ul><li>`Binned2x2` - Combines pixels for a smaller file size image at lower resolution.  When `binning` is set to `Binned2x2` the sensor combines 4 pixels in a 2x2 neighborhood to create a single pixel. The resulting image is 1/4th the size of an `Unbinned` image, but with lower resolution. <li>`Unbinned` - The operation of combining pixels to achieve smaller file images is not performed.</ul> _Please note that acquiring images in either "binned" or "unbinned" mode is not a feature available for all sensors. Choosing these modes for sensors that do not support them will be ignored by the API._ |
| `applyLut`     | boolean     | Apply contrast-optimizing map. When this value is `true`, the image will be enhanced with a nonlinear map described by `LutInfo`.     |
| `context`       | object     |  An arbitrary object that can be used to store custom information about an acquisition session. This data will be available in the `ImageInfo.acquisitionInfo` property of the resulting image.                    |

Back to <a href="#GetAllImages">Get All Images</a> or to <a href="#GetImage">Get Image</a>

### <a name="LutInfo"></a> LutInfo

| Name             | Type                     | Description                            |
| --------         | --------                 | ------------------------------------   |
| `gamma`         | number (double)          | Gamma value used in map |
| `slope`         | number (double)          | Slope value used in map |
| `offset`        | number (double)          | Offset value used in map |
| `totalGrays`    | number (integer)         | Total number of gray values in original (unmapped) image   |
| `minimumGray`   | number (integer)         | Minimum gray value in original (unmapped) image              |
| `maximumGray`   | number (integer)         | Maximum gray value in original (unmapped) image              |

Back to <a href="#GetAllImages">Get All Images</a> or to <a href="#GetImage">Get Image</a>

### <a name="ExposureInfo"></a> ExposureInfo

| Name              | Type                     | Description                          |
| --------          | --------                 | ------------------------------------ |
| `min`     | number (double)         | Minimum value of the exposure scale           |
| `max`     | number (double)         | Maximum value of the exposure scale           |
| `low`     | number (double)         | Low end of the optimal exposure range         |
| `high`    | number (double)         | High end of the optimal exposure range        |
| `optimum` | number (double)         | optimal value for a good exposure in the range [low, high] |
| `value`   | number (double)         | Measured exposure value               |

Back to <a href="#GetAllImages">Back to Get All Images</a> or to <a href="#GetImage">Get Image</a>



