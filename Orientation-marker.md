The DSIO API does not provide a way to add an orientation marker to the generated X-ray image. However, you can add an orientation marker within your own application.
Depending on the rotation selected during the acquisition session and therefore the position of the sensor in the patient’s mouth, the orientation marker must be placed at different positions:


|Rotation|Sensor alignment|Orientation marker position|
|---|---|---|
|0 °|<img width="122" height="202" alt="sensor-0" src="https://github.com/user-attachments/assets/a8b02951-7ef2-4244-a574-36aaf9674bd5" />|<img width="144" height="192" alt="x-ray-0" src="https://github.com/user-attachments/assets/d954ca61-b5b1-4a90-beea-e3e1d8b6fbca" />|
|90 °|<img width="175" height="112" alt="sensor-90" src="https://github.com/user-attachments/assets/422ba016-e491-475f-a2d7-eaabf540a45f" />|<img width="182" height="136" alt="x-ray-90" src="https://github.com/user-attachments/assets/bc83fc9c-0039-4a11-8f20-9f12068bfd11" />|
|180 °|<img width="127" height="196" alt="sensor-180" src="https://github.com/user-attachments/assets/875eed53-b6ae-4677-a035-297fba0bff9d" />|<img width="195" height="117" alt="sensor-270" src="https://github.com/user-attachments/assets/7e74bdaa-6e99-4ec9-bc56-0d2dc798e506" />|
|270 °|<img width="135" height="181" alt="x-ray-180" src="https://github.com/user-attachments/assets/f29f3be6-30d3-46a9-82c1-b2309a8d2302" />|<img width="182" height="134" alt="x-ray-270" src="https://github.com/user-attachments/assets/0041f331-4448-4071-96a6-47e034853437" />|

The exact technical implementation depends on the programming language you use. If you add the orientation marker directly to the PNG file with an image library, please make sure to keep a copy of the original image that you received from the DSIO API. The Filter API requires the unchanged image without the orientation marker.

Another option is to display the orientation marker as an overlay when showing the X ray image to the end users.  In general, it is up to the implementing third party how to display the orientation marker. However, please ensure that it does not cover too much of the X‑ray image, and keep in mind that it should be visually distinct from the background, e.g., by inverting the background color.