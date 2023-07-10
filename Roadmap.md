# Roadmap

## Step 1
Client application / API development 
* React vite + swc  
> [Source](https://github.com/FlipAR-art/FlipAR)

> [Documentation](https://github.com/FlipAR-art/FlipAR/wiki)
* Strapi JS + pm2 + MySQL
> [Source](https://github.com/FlipAR-art/Api)

> [Documentation](https://github.com/FlipAR-art/Api/wiki)

## webcams

How to get the list of webcam connected

```
// Check if the MediaDevices API is supported by the browser
if (navigator.mediaDevices && navigator.mediaDevices.enumerateDevices) {
  // Call the enumerateDevices method to retrieve device information
  navigator.mediaDevices.enumerateDevices()
    .then(function(devices) {
      // Filter the devices to retrieve only videoinput devices (webcams)
      var webcams = devices.filter(function(device) {
        return device.kind === 'videoinput';
      });

      // Iterate over the webcams and display their information
      webcams.forEach(function(webcam, index) {
        console.log('Webcam ' + (index + 1) + ': ' + webcam.label);
      });

      // If no webcams are found
      if (webcams.length === 0) {
        console.log('No webcams found.');
      }
    })
    .catch(function(err) {
      console.error('Error retrieving devices:', err);
    });
} else {
  console.error('The MediaDevices API is not supported by this browser.');
}
```
### Authentication
* Email
* Google
* Facebook
* Instagram
* TikTok
* LinkedIn 
* GitHub

## User profile
### Preferences
* Language
* Display: Light / Dark mode
* Editor preferences
* Storage
* Hosting
* Scenes

## Scene Preferences
* XR/VR/AR 
* TensorFlow
> LLM settings

> Detection settings
* Animation preferences
> loop

> reactive and 3D speed optimization

> Gltf preferences

* WebGL render preferences
> Post-processing

## Scene Editor
### Theatre JS animation framework
* custom menu 
* saveJson to API
* loadJson from API
* GLTF compression and optimization

## Scene player

## QRCODE