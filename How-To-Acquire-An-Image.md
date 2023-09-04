This is a quick overview of the basic API operations needed to acquire an image. This exercise can be performed using the Sensor Plugin and Postman or other API browser that supports API calls to a running service, such as cUrl.

## Service Endpoint

First you must identify the endpoint address for the Intraoral Device Modality API that you wish to use. For example, the Sensor Plugin commonly installs with the default endpoint: `https://localhost:43809/api/dsio/modality/v1`. All API calls will be formed by pre-pending the endpoint with the relative API call identified in the documentation.

## Authentication

The DSIO Modality Api uses Basic Authentication and requires the caller to supply the Api Username and Api Key as the password. Make sure you supply these credentials with each API call.

## API Calls

1. Select a Device

    `GET /devices`

    Use the `Get All Devices` API method to retrieve a list of supported devices and their status. Select a device with the status `Available`. Once a device is selected, take note of the `deviceId` property as you will need this in other API calls.

1. Verify Sensor Connectivity (optional)

    `GET /devices/{deviceId}/sensor`

    Make sure that the device has a sensor connected. You can use the `Get Sensor Info` and make sure that a valid sensor is returned. If you skip this step, then the AquisitionStatus will report `NoSensor` until a sensor has been connected.

1. Create an Acquisition Session

    `POST /acquisition`

    To start imaging with the device, use the `Create Acquisition Session` API to create a session. Make sure you populate the `deviceId` property of the `AcquisitionSessionInfo` body. The API returns an `AcquisitionSession` that contains a `sessionId`. Take note of the `sessionId` as you will need it in future calls.

1. Enable Acquisition

    `PUT /acquisition/{sessionId}/info`

    To enable the sensor for an exposure, call the `Update Acquisition Info` API with the `enable` property of the `AcquisitionInfo` object set to true.

1.  Wait for Exposure

    `GET /acquisition/{sessionId}/status`

    To determine when an exposure has taken place, call the `Get Acquisition Status` API. If the state property is `Ready`, then the sensor is waiting for an exposure. When the sensor is exposed, the state property will cycle through the following states:
        
        1. Reading
        2. Processing
        3. Storing
        4. NewImage
        5. NoAcquisitionInfo

    You may miss one or more states depending on how frequently you call the `Get Acquisition Status` API, but that is not critical. Once the exposure is complete, the `AcquisitionStatus` object will have a new value for `totalImages` and a new value for `lastImageId`.

    To ensure that you receive every status, you may use the `Subscribe to Acquisition Status Events` API. With this API, status information is sent to the subscriber each time it changes as long as the subscription remains open.

2. Retrieve Info about the Image

    `GET /acquisition/{sessionId}/images/{imageId}`

    Using the `lastImageId`, you can retrieve detailed information about the image that was just captured by calling the `Get Image Info` API. This call returns an `ImageInfo` object.

3. Retrieve the Image Media

    `GET /acquisition/{sessionId}/images/{imageId}/media`

    The `imageUrl` property of the `ImageInfo` object contains the formatted URL for this API. Issue a GET request to this endpoint to retrieve the image media.

4. End the Session

    `DELETE /acquisition/{sessionId}`

    When you are finished working with the device, call the `Delete Acquisition Session` API. This frees the device for use by other clients.
