## 什么是 Tobii 追踪器？

在 **Windows**上, 你可以使用 [Tobii Eye Tracker 5 或 4C](https://gaming.tobii.com/product/eye-tracker-5/) 来改进您的眼睛和头部跟踪数据。

其他 Tobii 追踪器 **未得到官方支持或测试**。

这些是特殊的跟踪器，您可以将其附加到屏幕底部。它们不进行任何面部特征跟踪（例如嘴巴、眉毛等），但可以 **非常准确地跟踪**您的 **头部位置/旋转和眼睛在屏幕上的注视位置**。 

[[https://raw.githubusercontent.com/wiki/Mouwoo/VTubeStudio/img/tobii_tracker_img.png|alt="Tobii Eye Tracker 5"]]

_**重要提示:**_ 如果你使用 **Tobii 4C 追踪器**, 并且除了眼动追踪之外还想使用头部追踪，则需要安装特殊的 Beta 版驱动程序版本的 **Tobii Experience**。 For more info, check [this page](https://help.tobii.com/hc/en-us/articles/4408130344337-Head-tracking-is-no-longer-working-for-those-using-Tobii-Core). This will also be described in more detail below.
欲了解更多信息，请查看此页面。这也将在下面更详细地描述。

## How do I use it?

You can set up Tobii eye- and head-tracking on the following screen, only shown on Windows:

[[https://raw.githubusercontent.com/wiki/Mouwoo/VTubeStudio/img/tobii_basic.png|alt="Tobii Eye Tracker Setup"]]

Make sure your Tobii eye-tracker is connected to your PC and works (outside of VTube Studio). To make sure that is the case, follow the setup guide provided by Tobii for the tracker, including **installing all required drivers/software** and properly **calibrating the Tobii tracker**.

### For Tobii Eye Tracker 5

1. Go to https://gaming.tobii.com/getstarted/
2. Select `"Tobii Eyetracking"`
3. Select `"Tobii Eye Tracker 5"`
4. Click `"Download Driver"` and install it to install `"Tobii Experience"`.
5. Run `"Tobii Experience"` to make sure it works well with your device and calibrate it.

### For Tobii Eye Tracker 4C

For the Tobii 4C, **head-tracking is not supported unless you use the beta driver**. If you do that, you may lose some of the Tobii-Windows-Accessibility features.

If you don't use the beta driver, you will only have eye-tracking available in VTube Studio.

1. Go to https://gaming.tobii.com/getstarted/
2. Select `"Tobii Eyetracking"`
3. Select `"Tobii Eye Tracker 4C"`
4. Select `"Tobii Experience - beta only"`, then click `"Download Driver"` and install it to install `"Tobii Experience"`. If you don't want to install the beta driver, select `"Tobii Eye Tracking Core Software"` instead (but then you will not have head-tracking).
5. Run `"Tobii Experience"` to make sure it works well with your device and calibrate it.

## What can I do with it in VTube Studio?

VTube Studio can use the Tobii tracker to **improve** the head-tracking and eye-tracking coming from your webcam or iOS/Android device. Depending on the options you've turned on, it does the following:

* **Overwrite iPhone/webcam head X/Y/Z position and rotation** as long as the Tobii tracker detects the head.
  * This position/rotation is very smooth and accurate. Most importantly, it does **NOT** have that annoying head-nod when you blink.
* **Overwrite iPhone/webcam eye X/Y** as long as the Tobii tracker detects the eyes.
  * If this is turned on, VTube Studio will also make sure the eyes will never fully close as long as the Tobii-tracker still detects your eyes. This solves the problem of eyes closing when you look down, for example on your keyboard or drawing tablet. This works well because the Tobii tracker is below your screen and very accurate, so it will be able to tell if the eyes are still open.

You can also visualize the gaze position. This position will be shown as white bubble/circle in the VTube Studio window. The coordinates for the gaze circle are the X/Y gaze coordinates within the screen the tracker is installed on, so the shown position will only be accurate if VTube Studio is on that screen and in fullscreen mode.

## Can I use the Tobii tracker by itself without any other webcam/phone tracking?

That's possible, **but not recommended**. The Tobii tracker does not support things like brow/mouth/etc. tracking so if you use the Tobii tracker by itself, you're probably not going to get the general tracking quality you're looking for.

## I've got issues blinking/winking with my Tobii tracker

Make sure you haven't accidentally set the tracker to only track one eye. You can do that in the **Tobii Experience** app.


[[https://raw.githubusercontent.com/wiki/Mouwoo/VTubeStudio/img/tobii_experience_eyes_on.png|alt="Tobii Eye Tracker Settings: Only track one eye"]]




