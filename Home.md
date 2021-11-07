Welcome to the landing page for the Dentsply Sirona Intraoral Modality API. The API is intended for developers seeking to manage the acquisition of intraoral images by USB- or wireless-connected sensors. The API is RESTful by design and does not require additional software or libraries. No dependency exists for Sidexis 4 software, which is also a product of Dentsply Sirona.

## General Information

An [Overview](https://github.com/dsimaging/dsio-modality-api/wiki/Overview) of the API includes more information regarding use cases and methods.

The [Guides](https://github.com/dsimaging/dsio-modality-api/wiki/Guides) section provides implementation guidelines and hints for developers using this API. Some examples include the following:

* [Displaying and Selecting a Device](Displaying-and-Selecting-a-Device)
* [How to Acquire an Image](How-To-Acquire-An-Image)
* [Image Mapping](Image-Mapping)
* [Persisting Data](Persisting-Data)

## Authentication

Use of the IO Modality API requires an API key and information regarding access to the API can be found in [Authentication](https://github.com/dsimaging/dsio-modality-api/wiki/Authentication). The API key serves as the password and, with the user name, provides the necessary credentials to authorize requests using the API.

## API

The API itself consists of two sections, [Devices](https://github.com/dsimaging/dsio-modality-api/wiki/Devices) and [Images](https://github.com/dsimaging/dsio-modality-api/wiki/Images), and all API calls can be found in either of these two areas. Devices includes the methods for obtaining the status and information about connected sensors. Images includes the methods for creating and managing an image acquisition session.


