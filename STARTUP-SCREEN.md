# Christmas startup animation

The firmware now plays a permanent Christmas greeting at every power-on for approximately 6.75 seconds, then starts the slideshow.

## SD card files

Copy the included `startup` folder to the root of the SD card. The resulting paths must be:

```
/startup/startup_frame_00.jpg
/startup/startup_frame_01.jpg
/startup/startup_frame_02.jpg
/startup/startup_frame_03.jpg
/startup/startup_frame_04.jpg
/startup/startup_frame_05.jpg
/startup/startup_frame_06.jpg
/startup/startup_frame_07.jpg
/startup/startup_frame_08.jpg
```

The images are pre-sized to 800×480 and are decoded with the firmware's existing JPEGDEC library. No additional Arduino library is required.

If the folder or first frame is missing, the firmware skips the greeting and continues to the slideshow. The startup images are stored outside `/photos`, so they will not appear in the photo gallery or slideshow.

## Install

1. Download `christmas_startup_frames.zip` from the ChatGPT conversation.
2. Extract the `startup` folder to the root of the SD card.
3. Leave the existing `photos` folder and its contents unchanged.
4. Insert the SD card and power on the frame.

The greeting is played every time the frame starts, regardless of season.
