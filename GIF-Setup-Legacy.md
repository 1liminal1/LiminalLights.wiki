# 🖼️ GIF Setup Guide (Legacy Method)

> ⚠️ **NOTE:** This guide is for older firmware (pre-v14.7.1)
>
> **Using newer firmware?** Try the **[New GIF Setup Method](GIF-Setup-New)** - it's simpler and more powerful!
>
> **How to check:** If you purchased your Prism before January 20th, 2026, or if you don't see "PixelForge" under Config in your WLED interface, use this legacy guide.

---

Transform your Prism-32 or Prism-64 into a custom animation display with GIFs, logos, and visual content.

## 🎯 What You'll Need

- **Prism-32 or Prism-64**
- **WiFi connection** - Make sure your device is connected [WiFi Setup Guide](WiFi‐Setup)
- **Computer or phone** to access the GIF Player interface

## 🔍 Step 1: Find Your GIF

Start by finding a GIF you'd like to display:

- 🌐 **[Giphy.com](https://giphy.com/)** - Massive library of GIFs for every mood and theme
- 🎨 **Create your own** - Use any GIF creation tool
- 📂 **Use existing files** - Any GIF file you already have

## ✂️ Step 2: Resize Your GIF

All GIFs need to be resized to **128x128 pixels** for optimal display:

1. 🌐 Go to **[ezgif.com/resize](https://ezgif.com/resize)**
2. 📁 Upload your chosen GIF
3. 📐 Set dimensions to: **Width: 128** and **Height: 128**
4. ✅ Click "Resize GIF!"
5. 💾 Download the resized version

## 🎮 Step 3: Access the GIF Player

Open the WLED GIF Player interface:

1. 🌐 Open your web browser
2. 📍 Navigate to: `http://[YOUR_DEVICE_IP]/gifplayer.htm`
   - Replace `[YOUR_DEVICE_IP]` with your Prism's IP address
   - Example: `http://192.168.1.100/gifplayer.htm`

💡 **Finding your device IP:** Check your router's connected devices or use the WLED app to find your Prism's IP address.

## 📤 Step 4: Upload and Manage GIFs

> ⚠️ **IMPORTANT STORAGE WARNING** ⚠️
> Your device has approximately **10MB total storage capacity**. Do NOT exceed this limit or your device may become unresponsive and require a factory reset. Monitor your storage usage in the GIF Player interface and delete unused GIFs regularly.

### Adding New GIFs:
1. 📂 **Drag and drop** your 128x128 GIF into the upload area, OR
2. 🖱️ **Click to select** and browse for your file
3. ⏳ Wait for upload to complete

### Managing Your Library:
- 🎬 **Show:** Click any GIF thumbnail to display it immediately
- ❤️ **Save as Preset:** Right-click the GIF and select "Save As Preset" to add it to your favorites
- 🗑️ **Delete:** Right-click and select "Delete" to remove unwanted GIFs
- ⏸️ **Pause/Play:** Use the control buttons to pause or resume animations

## 🎨 Pro Tips

- **File Size:** Device has ~10MB total storage for all GIFs
- **Frame Rate:** 15-20 fps works well for most content
- **Content:** Simple animations often look better than complex ones
- **Logos:** Static logos work great and don't strain the display
- **Testing:** Always preview your GIF before saving as a preset

## 🔧 Troubleshooting

❌ **GIF won't upload?**
- Check total storage usage (don't exceed 10MB total)
- Ensure it's exactly 128x128 pixels
- Try a different browser

❌ **Can't access GIF Player?**
- Verify your device's IP address
- Make sure you're on the same WiFi network
- Check that your Prism is powered on and connected

❌ **GIF looks distorted?**
- Double-check the 128x128 pixel dimensions
- Try reducing the frame rate
- Simplify the animation content

## 🆘 Still Having Issues?

If you're experiencing problems with GIF setup:

🐛 [Report an Issue](https://github.com/1liminal1/LiminalLights/issues) - We'll help you get your animations running!

---

## 🔗 Next Steps

Once you've mastered GIF setup, explore these guides:

- 🎨 [WLED Configuration](WLED-Setup) - Mix GIFs with WLED effects
- 🏠 [Smart Home Integration](Smart-Home-Setup) - Automate your displays
- 🏠 [Back to Home](Home) - Return to main wiki

---

*Ready to bring your Prism to life with custom animations! 🎬*
