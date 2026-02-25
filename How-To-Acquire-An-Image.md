This is a quick overview of the basic API operations needed to acquire an image. This exercise can be performed using the Sensor Plugin and Postman or other API browser that supports API calls to a running service, such as cUrl.

## Service Endpoint

First you must identify the endpoint address for the Intraoral Device Modality and Filter API that you wish to use. For example, the Sensor Plugin commonly installs with the default endpoint:

* Modality API: `https://localhost:43809/api/dsio/modality/v1`
* Filter API: `https://localhost:43809/api/dsio/filters/v1`

## Authentication

The DSIO Modality Api uses Basic Authentication and requires the caller to supply the Api Username and Api Key as the password. Make sure you supply these credentials with each API call.

## API Calls

1. Select a Device

    `GET /api/dsio/modality/v1/devices`

    Use the `Get All Devices` API method to retrieve a list of supported devices and their status. Select a device with the status `Available`. Once a device is selected, take note of the `deviceId` property as you will need this in other API calls.

2. Verify Sensor Connectivity (optional)

    `GET /api/dsio/modality/v1/devices/{deviceId}/sensor`

    Make sure that the device has a sensor connected. You can use the `Get Sensor Info` and make sure that a valid sensor is returned. If you skip this step, then the AquisitionStatus will report `NoSensor` until a sensor has been connected.

3. Create an Acquisition Session

    `POST /api/dsio/modality/v1/acquisition`

    To start imaging with the device, use the `Create Acquisition Session` API to create a session. Make sure you populate the `deviceId` property of the `AcquisitionSessionInfo` body. The API returns an `AcquisitionSession` that contains a `sessionId`. Take note of the `sessionId` as you will need it in future calls.

4. Enable Acquisition

    `PUT /api/dsio/modality/v1/acquisition/{sessionId}/info`

    To enable the sensor for an exposure, call the `Update Acquisition Info` API with the `enable` property of the `AcquisitionInfo` object set to true.

5.  Wait for Exposure

    `GET /api/dsio/modality/v1/acquisition/{sessionId}/status`

    To determine when an exposure has taken place, call the `Get Acquisition Status` API. If the state property is `Ready`, then the sensor is waiting for an exposure. When the sensor is exposed, the state property will cycle through the following states:
        
        1. Reading
        2. Processing
        3. Storing
        4. NewImage
        5. NoAcquisitionInfo

    You may miss one or more states depending on how frequently you call the `Get Acquisition Status` API, but that is not critical. Once the exposure is complete, the `AcquisitionStatus` object will have a new value for `totalImages` and a new value for `lastImageId`.

    To ensure that you receive every status, you may use the `Subscribe to Acquisition Status Events` API. With this API, status information is sent to the subscriber each time it changes as long as the subscription remains open.

6. Retrieve Info about the Image

    `GET /api/dsio/modality/v1/acquisition/{sessionId}/images/{imageId}`

    Using the `lastImageId`, you can retrieve detailed information about the image that was just captured by calling the `Get Image Info` API. This call returns an `ImageInfo` object.

7. Retrieve the Image Preview

    `GET /api/dsio/modality/v1/acquisition/{sessionId}/images/{imageId}/preview`

    The `imageUrl` property of the `ImageInfo` object contains the formatted URL for this API. Issue a GET request to this endpoint to retrieve the image media.

    It is highly recommended to show the preview image before displaying the unfiltered image. This reduces the user's waiting time and allows them to quickly confirm that the captured image includes the full area of interest.

8. Retrieve the Unfiltered Image Media

    `GET /api/dsio/modality/v1/acquisition/{sessionId}/images/{imageId}/media`

    The `imageUrl` property of the `ImageInfo` object contains the formatted URL for this API. Issue a GET request to this endpoint to retrieve the image media.

    It is highly recommended to show the unfiltered image after the preview and before the filtered image, as it provides a higher resolution immediately and reduces the waiting time until the filtered image becomes available.

9. Retrieve the Unfiltered Image Media

    **Important: The next steps are mandatory. Dentsply Sirona requires that all X‑ray images shown to the user default to the General filter with 70% sharpness.**

    `POST /api/dsio/filters/v1/images/modality`

    Body:

    `{"sessionId": "{{sessionId}}", "imageId": "{{imageId}}"}`

    The `sessionId` is the ID that is created in step 3. The `imageId` is the ID of the image that you want to filter and is returned in step 5.
The ID in the returned JSON is the filtered image ID, which is required in the next step.

10. Retrieve filtered image

    `POST /api/dsio/images/{filteredImageId}/filters/supreme`

    Replace filteredImageId with the ID retrieved in step 9.

    Note: Please keep in mind that the endpoints are device‑specific. The /supreme endpoint is for the Schick 33 or Xios XG Supreme sensors. AE sensors, for example, require the /ae endpoint. For more information about the filter API, please take a look at our [Filter API documentation](https://github.com/dsimaging/dsio-filters-api).

    Body:

    `{"task": "general", "sharpness": 70}`

    The Schick 33, Xios XG Supreme, or AE sensors should always display the image with the General filter at 70% sharpness by default. Additionally, there are other filters available that should be selectable by users with their respective default settings.

* Schick 33, Xios XG Supreme or AE Sensors
    * Task: general; Sharpness: 70%
    * Task: endodontic; Sharpness: 70%
    * Task: periodontic; Sharpness: 70%
    * Task: restorative; Sharpness: 50%
    * Task: hygiene; Sharpness: 70% (not available for AE sensors)
* Xios XG Select and Schick Elite Sensors (requires no sharpness parameter, default filter should be edgePro)
    * Task: smooth
    * Task: edgeLow
    * Task: edgeHigh
    * Task: edgePro


11. End the Session

    `DELETE /api/dsio/modality/v1/acquisition/{sessionId}`

    When you are finished working with the device, call the `Delete Acquisition Session` API. This frees the device for use by other clients.
