[`SWITCH TO SCRIPTING`](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Setup-Manager-(Script-Reference))

The **Setup Manager** let you set all configuration parameters for your multiuser session. It defines how many marker images are required, their scaling ratio before sending them across the network, and how long a marker takes to be scanned. It exposes some fields used to give users visual feedback while using the app. The Manager interacts with other **AR Trackable Managers** to create the multiuser session as well.

![ARC Setup Manager inspector preview](https://github.com/liggiorgio/ar-collaborative/blob/master/Wiki/wiki_07.png)

## Properties

| Property | Function |
|----------|----------|
| **Minimum Count** | The minimum number of marker images that must be capture for setup. This value cannot be smaller than 2. |
| **Scaling Factor** | How much to resize images before sharing them with other users in the session. A value of 1 means that images captured from the camera stream will not be scaled; a value of 0.5 will scale images down to 50%. |
| **Scanning Time** | How much time each user to scan a single marker image. More time makes the image tracking more stable before registering the marker position in the physical space. |
| **Autocreate Session** | If enabled, establish the Session Reference Frame automatically after a countdown. Disable to let users validate scanning results before creating the Session Reference Frame manually. |
| **Delay Time** | Countdown to automatically create the Session Reference Frame. Only available if *Autocreate Session** is enabled. |
| **Plane Manager** | Reference to an AR Plane Manager component in your scene. |
| **Raycast Manager** | Reference to an AR Raycast Manager component in your scene. |
| **Tracked Image Manager** | Reference to an AR Tracked Image Manager component in your scene. |
| **Static Scene Prefab** | The compound GameObject to instantiate after creating the Session Reference Frame. Its state is never synchronised, so it should contain static objects only. |
| **Scanning Prefab** | The GameObject to instantiate when a marker image is being tracked. It is automatically destroyed after **Scanning Time** seconds or if the image tracking stops. |
| **Marker Scanned Prefab** | The GameObject to instantiate when a marker image has been tracked for **Scanning Time** seconds. It is automatically destroyed after the Session Reference Frame is created. |
| **Marker Finalised Prefab** | The GameObject to instantiate at the marker images positions when the Session Reference Frame is created. It is used for visual purposes only. It must be manually destroyed after instantiating.

## Events

| Property | Function |
|----------|----------|
| **Image Captured** | A UnityEvent invoked when the session host captures an image by calling the `CaptureImage()` function. The provided argument is a `Texture2D` that will be used in the tracked image library. Invoked for the session host only. |
| **Capture Completed** | A UnityEvent invoked when the session host confirms currently captured images by calling the `SubmitCapturedImages()` function. Invoked for the session host only. |
| **Manifest Received** | A UnityEvent invoked when clients are prompted by the host with a description of incoming images. The provided argument is an `int[]` whose length is the total number of images, and each value represents the number of chunks for that image. On the host, the array is filled with zeroes because marker images are already available. |
| **Chunk Received** | A UnityEvent invoked when clients receive a marker image chunk. The provided arguments are an `int` that refers to the *n*-th image in the Manifest. And a `float` that represents the current download progress (`[0, 1]`) for that image. |
| **Marker Received** | A UnityEvent invoked when clients complete downloading a marker image. The provided arguments are an `int`, which refers to the *n*-th image in the Manifest. And the `Texture2D` is the marker image that will be used in the tracked image library. |
| **Receiving Complete** | A UnityEvent invoked when clients complete downloading all marker images. It is invoked after the last Marker Received. |
| **Marker Scanned** | A UnityEvent invoked when clients complete scanning a marker image. The provided argument is an `int`, which refers to the *n*-th image in the Manifest. |
| **Scanning Complete** | A UnityEvent invoked when clients complete scanning all marker images. It is invoked after the last Marker Scanned. |
| **Session Anchor Created** | A UnityEvent invoked when the Session Reference Frame GameObject, which contains an [AR Anchor](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@4.1/api/UnityEngine.XR.ARFoundation.ARAnchor.html) component, is created. |

---

<div align="center">

| [⟨ Prev](https://github.com/liggiorgio/ar-collaborative/wiki/Components) | [Next ⟩](https://github.com/liggiorgio/ar-collaborative/wiki/ARC-Session-Listener) |
|-|-|

</div>