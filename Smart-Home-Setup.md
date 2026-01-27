# 🏠 Smart Home Setup Guide
Connect your Prism LED cube to Alexa and Home Assistant for voice control, automation, and advanced smart home features.

## 🗣️ Adding Your Prism to Alexa

Since Alexa emulation is enabled by default on your Prism devices, setup is simple:

### Step 1: Ensure Compatible Network
1. 📶 Make sure both your Alexa device and Prism are on the same 2.4GHz WiFi network
2. 🌐 If your router broadcasts both 2.4GHz and 5GHz on the same name, temporarily disable 5GHz during setup

### Step 2: Discover Your Device
1. 🎤 Simply say: **"Alexa, discover devices"**
2. ⏱️ Wait for Alexa to scan your network (about 30-60 seconds)
3. ✅ Your Prism should appear automatically in the Alexa app

### Step 3: Control Your Prism
Once discovered, you can use voice commands like:
- *"Alexa, turn on [Prism name]"*
- *"Alexa, set [Prism name] to 50%"*
- *"Alexa, turn off [Prism name]"*

## 🏠 Adding Your Prism to Home Assistant

### Step 1: Install the WLED Integration
1. 🔧 Go to **Settings > Devices & Services**
2. ➕ In the bottom right corner, select the **Add Integration** button
3. 🔍 From the list, select **WLED**
4. 💾 Install the integration

### Step 2: Auto-Discovery
1. 🔄 Once the integration is installed, it will automatically discover your WLED devices
2. 📋 The discovered devices will be listed on the integrations page
3. ⚙️ Click **Configure** to complete the setup

### Step 3: Customize Your Setup
1. 🏷️ Rename your entities for clarity (e.g., "Living Room Prism")
2. 🎨 Create custom scenes and automations
3. 📱 Add to your Home Assistant dashboard

## 🔧 Troubleshooting

### Common Issues and Solutions

❌ **Alexa can't find my Prism?**
- Ensure both devices are on the same 2.4GHz network
- Try power cycling both your Prism and Alexa device
- Wait 30 seconds, then try "Alexa, discover devices" again

❌ **Home Assistant not discovering device?**
- Make sure the WLED integration is properly installed
- Check that your Prism and Home Assistant are on the same network
- Try manually adding by IP address in the WLED integration

❌ **Device appears offline in smart home apps?**
- Verify your Prism has a stable WiFi connection
- Check if your Prism has a static IP address assigned
- Restart your smart home hub/app

❌ **Voice commands not working?**
- Make sure you're using the exact device name Alexa recognized
- Try renaming your device to something simpler in the Alexa app
- Ensure your Prism is powered on and connected

## 🆘 Still Having Issues?

If you're still experiencing problems after trying the troubleshooting steps:

🐛 [Report an Issue](https://github.com/1liminal1/LiminalLights/issues) - We'll help you get connected!

---

## 🔗 Next Steps

Once connected, check out these guides:
- 🎨 [WLED Configuration](WLED-Setup) - Customize effects and patterns  
- 🖼️ [GIF Content Guide](GIF-Setup) - Upload custom animations (choose your firmware version)
- 📶 [WiFi Setup Guide](WiFi-Setup) - Connect your device to WiFi
- 🏠 [Back to Home](Home) - Return to main wiki

---

*Having trouble? Don't hesitate to reach out - we're here to help! 🚀*