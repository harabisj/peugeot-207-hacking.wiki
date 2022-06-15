# Main idea

* I want the camera to be powered directly from fuse box with wires routed along the wind shield.
* I want the camera to start recording after starting the car and to stop recording shortly after the ignition is turned off.
* I want to be able to have the camera recording even after the ignition being stopped on demand (police interaction, after accident).
* I want to be able to control this by button that will be in design with rest of the car controls.

# Parts
## Camera

As the dashcam I have choosen **70mai Dash Cam Pro Plus** featured in this review: [YouTube - Andrew Lam](https://www.youtube.com/watch?v=A6Wg4HMHKJ8), where you can find many reasons why it's currently probably the best choice. My priorities were the secondary rear camera and good system of notification of SD card errors.

I ordered it at [Mall.cz](https://www.mall.cz/digitalni-kamery/70mai-dash-cam-pro-plus-se-zadni-kamerou-70mai-rc06-100055174430) for **2 290 CZK** (~97 USD).

## Step-down converter

To be able to power the camera by the car's main battery, I had to obtain 12 V to 5 V converter. I got mine from [Dratek.cz](https://dratek.cz/arduino/2036-buck-step-down-menic-dc-6-24v-12v-24v-na-5v-3a-usb.html) for **54 CZK** (~2.3 USD). You can definitelly get it cheaper from Ebay or Aliexpress.

## Fuse tap

In order to get access to the power from battery by the least invasive way I got myself two fuse taps from [Dratek.cz](https://dratek.cz/arduino/48196-adapter-na-pojistky-do-auta-mini-tap-12v-10a.html), each for **69 CZK** (~2.9 USD).

## Central lock button

To keep everything in design I chose to use same kind of button you can find on the bottom of the central dashboard. It is typically used to control central locking, parking assistant, ESP etc. Part number of this button is `96570636XT`.

![Central lock buttons on dashboard](https://user-images.githubusercontent.com/50618887/173880852-aad677e0-f8dd-470f-834a-411ea7d8b1ac.png)

I got the new button from local junkyard for 100 CZK (~4.22 USD).

![The new button](https://user-images.githubusercontent.com/50618887/173881744-1acc9f87-55fe-4ffe-9798-48ca4cec4d68.png)

I also figured out the pinout of this button:

![20220614_141834292_iOS](https://user-images.githubusercontent.com/50618887/173892630-6fb4f7fc-7278-4b18-8813-9a450acace9c.png)

| Pin |      Color     |     Meaning    |
|:---:|:--------------:|:--------------:|
|  1  |     Orange     | Indication LED |
|  3  | Green / yellow |  Common ground |
|  4  |      Blue      |    Backlight   |
|  6  |       Red      |     Switch     |

## Bistable relay

Since the button operates as momentary switch, I'll need to add bistable relay to be able to control the power delivery to the step-down converter. Once again I'm getting it from [Dratek.cz](https://dratek.cz/arduino/7292-bistabilni-rele-modul-12v-se-spinacem.html), this time for **79 CZK** (~3.34 USD).

# Finished circuit
![Camera power circuit](https://user-images.githubusercontent.com/50618887/173878535-111fb957-3b5e-4cef-9f7b-3889f040ceed.png)

