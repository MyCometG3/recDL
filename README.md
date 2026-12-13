# recDL

recDL is a simple, AV capture application for Blackmagic DeckLink devices.

- __Requirement__: macOS 12.0 or later (26.x, 15.x, 14.x, 13.x, 12.x).
- __Capture Device__: Blackmagic DeckLink devices/UltraStudio devices.
- __Restriction__: Compressed/Synchronized/IP captures are not supported.
- __Dependency__: Blackmagic_Desktop_Video_Macintosh (11.4-11.7, 12.0-12.9, 14.0-14.2, 15.0-15.3.1, **16.0-16.6**).
- __Framework__: DLABridging + DLABCaptureManager (Embedded)
- __Architecture__: Universal binary (x86_64 + arm64)

#### Basic feature
- One click recording
- One click preview for Video/Audio
- Wide 16:9 or Legacy 4:3 screen video
- Multichannel audio (2/8/16 or none)
- Direct transcoding to H264+AAC.mov
- Direct transcoding to ProRes422+AAC.mov

#### Scripting feature
- Basic AppleScript support
- Automated file name creation based on date/time
- Recording limiter support
- AutoQuit support after recording is finished

#### Advanced feature
- YUV422 pixel format processing
- Non square pixel video support
- Strict pixel aspect ratio (e.g. 40:33 for NTSC-DV source)
- Clean aperture (e.g.720x480 <-> 704x480 for NTSC-DV source)
- ColorPrimaries/TransferFunctions/YCbCrMatrices ready
- LPCM Audio format recording support
- Multichannel audio (2 for Stereo, 8 or 16 for discrete)
- HDMI surround audio (up to 8 channels)
- SMPTE timecode ready (* Depends on video source - VANC)

#### Development environment
- macOS 26.5.1 Tahoe
- Xcode 26.5
- Swift 6.3.2

#### License
- The MIT License

Copyright © 2016-2026年 MyCometG3. All rights reserved.
