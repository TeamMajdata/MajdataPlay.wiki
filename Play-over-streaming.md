# Preface

You can play over streaming by using a software that can offer low latency, high frame rates, native touch event pass through (such as combination of `Sunshine` & `Moonlight`).

> [!WARNING]
> Requires supported high-end GPUs and mobile devices with iOS or Android (iPad is recommended).
>
> Requires a stable WiFi or ethernet environment.
>
> Requires `MajdataPlay` version `Alpha 3.7` or higher.
>
> Experience is not as good as any native mobile rhythm game, ***please do NOT try to use it as a alternative to a big iPod!***

***

# Streaming to your mobile devices

## 1. Download `Sunshine` on your gaming PC

1. Download from [here](https://github.com/LizardByte/Sunshine/releases/tag/v2025.122.141614).

2. Install and open it to set up as a Sunshine server on your lan.

> [!NOTE]
> You need to get other things ready by yourself.
>
> You can also use `Apollo`, a fork of `Sunshine` with modified functions.

## 2. Download `Moonlight` on your mobile devices

1. [Google Play](https://play.google.com/store/apps/details?id=com.limelight&pcampaignid=web_share) for Android devices<br>

    [App Store](https://apps.apple.com/cn/app/moonlight-game-streaming/id1000551566) for iOS devices.

2. Pair your `Sunshine` server with your mobile devices.

3. Set the touch mode to native-touch or native-touch only mode.

***

# Optimize touch settings to improve the touch experience

## 1. On your mobile devices

* **Turn off gestures:**<br>
    Turn off multi-touch gestures of your mobile devices, use the corresponding feature to prevent swiping up from causing the app to exit (such as `Guided Access` on iOS).

* **Choose the right streaming parameters:**<br>
    Adjust the resolution, bitrate, and frame rate in `Moonlight` to make your devices streaming smoothly, usually, higher parameters mean higher device requirements.

## 2. On your Gaming PC

Open regedit by using `Start+R` and type `regedit`

* **Turn off all touch guestures by using registry editor:**<br>
    ![image](https://github.com/user-attachments/assets/b1d56832-f38b-4b54-941d-b5cd03f6f682)

* **Turn off windows touch prediction latency by using registry editor:**<br>
    ![image](https://github.com/user-attachments/assets/b355f55c-ae55-43d7-b0ea-711d6fec1a07)

* **[OPTIONAL] Forcefully terminate the exlporer.exe process to avoid extra gestures:**<br>
    Use this command:
    ```cmd
    taskkill -f -im explorer.exe
    ```
* **Modify `settings.json` of `MajdataPlay`:**<br>
    Open it with your text editor and set the parameter of `TouchSimulationRadius` to `0.6` to `0.7` (Up to you):
    ```json
    ...
    "TouchPanel": {
      ...
      "TouchSimulationRadius": 0.5
    }
    ...
    ```

***

Enjoy it!