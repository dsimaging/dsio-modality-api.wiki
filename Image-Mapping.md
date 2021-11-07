The Modality API produces images with minimal image processing. This page describes the basic steps used to produce an image and what features can be controlled by API consumers.

## Image Calibration
Every sensor supported by the Modality API performs the basic steps to read image data from the sensor and apply the required manufacturer processes to properly calibrate the image. These steps are applied for every exposure and cannot be disabled.

## Image Mapping
After the image has been calibrated, it is typically represented as a 12-bit x-ray image, where lower gray scale values represent radiopaque anatomy. This representation is not useful for the clinician. It is inverted from the typical presentation (i.e., lower gray level represents bone, while higher gray levels represent air) and the range of gray levels is not maximized in order to present optimal contrast.

### LutInfo
To provide a useful image, the Modality API will apply a non-linear gamma map to the calibrated image. This mapping operation will invert the image and optimize the contrast so that it can be easily presented as a 16-bit grayscale image. When an image is retrieved by the API, the `ImageInfo` object will contain a `LutInfo` property that describes this mapping operation that was performed. The `LutInfo` object contains the following properties:



| Name             | Type                     | Description                            |
| --------         | --------                 | ------------------------------------   |
| `gamma`         | number (double)          | Gamma value used in map |
| `slope`         | number (double)          | Slope value used in map |
| `offset`        | number (double)          | Offset value used in map |
| `totalGrays`    | number (integer)         | Total number of gray values in original (unmapped) image   |
| `minimumGray`   | number (integer)         | Minimum gray value in original (unmapped) image              |
| `maximumGray`   | number (integer)         | Maximum gray value in original (unmapped) image              |
---

It is typical for the minimum gray value to be larger than the maximum gray level. This way, the mapping operation produces an inverted non-linear optimized image. 

The values in `LutInfo` can be used to create a Lookup table (LUT) the represents the mapping operation. The equation used for this operation is: 

>
> Y = m(x&prime;<sup>&gamma;</sup>) + b
> 
> where
> * m is the slope
> * b is the offset
> * &gamma; is the gamma value
> * x&prime; is a normalized pixel scaled to the range [0,1]
>

Knowing this, the original pixel data (X) can be recovered from the mapped pixel (Y) using the LutInfo:

> 
> X = (X<sub>max</sub> - X<sub>min</sub>) * [(Y - b) / m]<sup>1/&gamma;</sup> + X<sub>min</sub>
> 
> where
> * m is the slope
> * b is the offset
> * &gamma; is the gamma value
> * X<sub>min</sub> is the minimum gray value
> * X<sub>max</sub> is the maximum gray value
> 

The above equation can be useful for API consumers that wish to unmap an image acquired via the Modality API.
___
**Note:**
Rather than implementing the unmapping operation described above, consider using the `Unmap` filter in the Dentsply Sirona Filters API.
___

### ApplyLUT
In additional to using the `LutInfo` to invert the gamma map applied to images, it is also possible for Modality API consumers to disable the gamma mapping so that the image produced is the original unmapped image. In this case, the `LutInfo` returned by the Modality API will be `null` or empty.

To disable the mapping, the `applyLut` property of `AcquisitionInfo` can be set to false. This must be performed by calling the *Update Acquisition Info* API for every image prior to exposure.