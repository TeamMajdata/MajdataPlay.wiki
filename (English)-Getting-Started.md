## How to use

For the big iPod, you need to ensure the touch sensors are connected to COM3, and the lights are connected to COM21.

Check your IO mode (Keyboard, IO4, HID), and set it in `setting.json`.

You may want to change the PID and VID for your device as well.

Group your songs by folder and put them in `MaiCharts\`, and you are good to go.

If you are not satisfied with audio latency, you can use an asio driver. [ASIO4ALL](https://asio4all.org/about/download-asio4all/) is a common choice.

If you encounter desync issues, try to tweak the sound control pannel: Turn off all audio enhancements and allow exclusive control.

## Online Charts

The api endpoints fills in by default now. 

Change `Online` to `true` in `setting.json` if you want to pull online charts from [Majnet](https://majdata.net). 

If you have majnet account, you can login by modify `setting.json` to enable chart reaction.

## Adjusting settings

You can use the in-game UI for most settings now.

## Keybindings

* Buttons: QWEDCXZA
* Exit Song: Num* (First side button 🔺 on your big iPod)

## Custom Adjusting

### Skin

Your skin can be grouped by folder, adjust `Skin` field in `settings.json` to use skin what you want (After Alpha1.0 )

Navigate to `Skins\` and replace the files you want.

### SFX/Voice/MovieBG

Navigate to `MajdataPlay_Data\StreamingAssets\` and replace the files you want.

You can find and replace the Allperfect and FullCombo animation in it as well.
