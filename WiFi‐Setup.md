# 📶 WiFi Setup Guide

Get your Prism LED cube connected to your wireless network and unlock smart features, remote control, and more.

## 🔌 Adding Your Device to WiFi

### Step 1: Power On Your Device
1. Make sure your Prism is plugged in and powered on
2. Wait for the device to boot up (about 30 seconds)

### Step 2: Connect to Device Access Point
1. 📱 Go to your iPhone or Android device's Wi-Fi settings
2. 🔍 Look for one of these Access Point names (depending on your model):
   - **Prism-8** (for Prism-8 models)
   - **Prism-16** (for Prism-16 models) 
   - **Prism-32** (for Prism-32 models)
   - **Prism-64** (for Prism-64 models)
   - **WLED-AP** (fallback name for any model)

3. 🔐 Enter the password: **wled1234**

### Step 3: Open the WLED Setup Page
1. 🌐 A setup page may pop up automatically — if it does, you're good to go!
2. 📱 **If nothing pops up**, open your browser and go to: **`http://4.3.2.1`**
   - 💡 *iOS users: Use Safari if the page doesn't appear automatically*
3. You'll see the WLED welcome page with lighting controls

### Step 4: Enter Your Home WiFi Details
1. ⚙️ Tap the **Config** (gear icon) on the WLED page
2. 📶 Select **WiFi Setup**
3. 📝 In the first **Network name** field, enter your home WiFi name (SSID)
4. 🔐 In the **Network password** field, enter your WiFi password
5. 💡 Leave all other settings as default — your router will assign an IP automatically
6. ✅ Tap **Save & Connect** at the bottom of the page

> ⚠️ **Important:** Your home WiFi must be **2.4GHz** — 5GHz networks are not supported

### Step 5: Reconnect to Your Home WiFi
1. 🔄 Your Prism will reboot and connect to your home network (takes about 10 seconds)
2. 📱 Switch your phone back to your normal home WiFi network
3. ✅ Your Prism is now on your network and ready to use!

> 💡 **Tip:** If the Prism can't connect to your WiFi, it will automatically re-open the Access Point so you can try again

## 📱 Installing and Setting Up the App

Scan one of the QR codes below to directly download the recommended app for your device:

### iOS App 📱
<img src="https://raw.githubusercontent.com/1liminal1/LiminalLights/main/docs/images/iOS_WLED_App.png" alt="iOS WLED App QR Code" width="200" height="200">

[iOS WLED Native](https://apps.apple.com/au/app/wled-native/id6446207239)
*Click the link or scan with your iPhone camera to download*

### Android App 🤖
<img src="https://raw.githubusercontent.com/1liminal1/LiminalLights/main/docs/images/Android_WLED_App.png" alt="Android WLED App QR Code" width="200" height="200">

[Android WLED Native](https://play.google.com/store/apps/details?id=ca.cgagnier.wlednativeandroid)
*Click the link or scan with your Android camera to download*

> 💡 **Tip:** The WLED Native app will automatically discover your Prism on your network — no need to enter an IP address!

> ⚠️ **Important: Do NOT update WLED if prompted!**
>
> If the app asks you to update your Prism's WLED firmware, **decline the update**. Your Prism comes with a specific WLED version configured for your hardware — updating can break audio reactivity, GIF display, and other custom features.

## ⚙️ Getting Started with Your Prism

1. 🎨 **Choose your effects** and customize colors
2. 🎵 **Select an audio reactive effect** for music sync
3. 🏠 **Set up smart home integration** — Use Home Assistant or say "Alexa, discover devices"

## 🔧 Troubleshooting

### Common Issues and Solutions

❌ **Can't find the Access Point?**
- Make sure your device is powered on and within 10 feet
- Try turning your Prism off and on again
- Wait 30 seconds after power-on before searching

❌ **Setup page doesn't appear after connecting to AP?**
- Open your browser and go to **`http://4.3.2.1`**
- On iOS, make sure you're using Safari
- Try typing the address again — don't use Google search, type it directly in the address bar

❌ **Password not working?**
- Double-check you're entering: **wled1234** (all lowercase)
- Make sure there are no extra spaces

❌ **App won't connect?**
- Ensure your phone and Prism are on the same WiFi network
- Try force-closing and reopening the app
- Reset your device by unplugging for 10 seconds

❌ **Can't connect to home WiFi?**
- Verify your home WiFi password is correct
- Make sure your network is 2.4GHz (5GHz not supported)
- Try moving closer to your router during setup

❌ **Connected but can't find your Prism?**
- Open the WLED Native app — it should discover your Prism automatically
- Check your router's admin page for connected devices
- If all else fails, reconnect to the Prism AP and check the WiFi Setup page for the assigned IP

## 🆘 Still Having Issues?

If you're still experiencing problems after trying the troubleshooting steps:

🐛 [Report an Issue](https://github.com/1liminal1/LiminalLights/issues) - We'll help you get connected!

---

## 🔗 Next Steps

Once connected, check out these guides:

- 🎨 [WLED Configuration](WLED-Setup) - Customize effects and patterns
- 🖼️ [GIF Content Guide](GIF-Setup) - Upload custom animations (Prism-32/64)
- 🏠 [Smart Home Integration](Smart-Home-Setup) - Alexa & Home Assistant setup (Prism-32/64)
- 🏠 [Back to Home](Home) - Return to main wiki

---

*Having trouble? Don't hesitate to reach out - we're here to help! 🚀*
