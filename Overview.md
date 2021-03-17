# Overview
The Dentsply Sirona Intraoral Modality API is a RESTful API that can be used to detect and identify intraoral sensors and their USB or wireless interfaces and to initiate and manage image acquisition from those devices.

The API is separated into two functional categories: 

1. [`Devices`](http://schickswlinux.schicknt.com/gitea/Sidexis/ds-io-modality-api-docs/wiki/Devices): includes the methods for obtaining the status and information about connected sensors
2. [`Images`](http://schickswlinux.schicknt.com/gitea/Sidexis/ds-io-modality-api-docs/wiki/Images): includes the methods for creating and managing an image acquisition session.

The API can be used as described in this documentation without the presence of Sidexis software.

## Typical Use Cases

The Dentsply Sirona Intraoral Modality API can be used for several purposes, including the following:

* 	Recognize sensors that are available for image acquisition
* 	Obtain detailed information regarding those devices
* 	Create, control, and delete an image acquisition session
* 	Monitor the status of exposure events
* 	Retrieve all images, or a specific image, with extended information.

## Document Structure

Each API call described in the documentation is divided into several sections. Let's look at those more closely. 

API calls are described on either the [`Devices`](http://schickswlinux.schicknt.com/gitea/Sidexis/ds-io-modality-api-docs/wiki/Devices) or the [`Images`](http://schickswlinux.schicknt.com/gitea/Sidexis/ds-io-modality-api-docs/wiki/Images) page of the documentation. If you are looking for methods that obtain the status and information about connected sensors, you will find them on the `Devices` page. For methods that create and manage an image acquisition session, these are described on the `Images` page.

### Methods

In this section you can find a brief introduction of what each API method does and how it can be used. The methods supported by the DS Intraoral Modality can be categorized by the following actions:

1. `GET` – Retrieves information about devices, images, or events
2. `POST` – Creates an acquisition session using the connected device
3. `PUT` – Enables image acquisition when acquisition information is available
4. `DELETE` – Deletes the session and its images to make the device available again.

The verbs `GET`, `POST`, `PUT`, and `DELETE` represent different ways in which an API method can accomplish a specific task. Each request also requires a base URL, which includes the version of the REST API, forming the following as an example: 

`https://localhost:43809/api/dsio/modality/v1` 

To refine the request further, choose either the devices or the images path, and any additional routes, described by the API, to complete the request, as in the following example for the Get Sensor Information method: 

`https://localhost:43809/api/dsio/modality/v1/devices/{deviceId}/sensor`

### Authorization

This section contains a list of authorization methods that support and validate API requests.

### Requests

Several methods include a request body, sometimes referred to as a payload, as an object in the form of JSON data. The following methods include a request body:

1. `POST` – Create Acquisition Session
2. `PUT` – Update Acquisition Session
3. `PUT` – Update Acquisition Information.

Additional information is supplied in the Body section.

### Path Parameters

Some methods require path parameters. A common path parameter for images methods is the `sessionId`, which is part of the endpoint needed for actions such as retrieving information about an image acquisition session:

`(GET /acquisition/{sessionId})`

In another example, a `sessionId` and an `imageId` are both required parameters when requesting detailed information about a particular image in the current acquisition session:

`(GET /acquisition/{sensorId}/images/{imageId})`