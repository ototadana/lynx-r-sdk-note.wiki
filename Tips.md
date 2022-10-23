# How to acquire camera images
**Image Data Format**
- TextureFormat.RGBA32
- width: 1536
- height: 1404

**Example**
```csharp
int width  = 1536;
int height = 1404;

lynx.LynxSXRAPI.EnableCopyCameraAnd3DImage(true);

var data = IntPtr.Zero;
lynx.LynxSXRAPI.GetCameraAnd3DImage(ref data)

var texture = new Texture2D(width, height, TextureFormat.RGBA32, false);
texture.LoadRawTextureData(data, width * height * 4);
```

**References**
- Lynx/Core/Utils/Scripts/CaptureVideoMng.cs


# How to save camera images as a video file
Use CaptureVideoMng.

**Public methods**

- RecordVideo
    - Start video capture
- StopVideo
    - Stop video capture

**Video file format**

- mp4
- width: 768
- height: 702
- default frame rate: 25
- bit rate: 2000000

**Video file path**

- ".../DCIM/Lynx/ScreenAndVideoShots/video_yyyy-MM-dd_HH-mm-ss.mp4”

**References**

- Lynx/Core/Utils/Scripts/CaptureVideoMng.cs
- Lynx/Core/Utils/Scripts/ScreenshotAndVideoUtilities.cs


# How to receive screen capture video on your PC

1. Attach **ScreenCaster** component to any object in the scene.
2. Access `http://<lynx-ip-address>:8010/` from your PC.

**Streaming video format**

- Motion JPEG (?)
- width: 512
- height: 468
- default frame rate: 25

**References**

- Lynx/Core/Utils/Scripts/ScreenCaster.cs