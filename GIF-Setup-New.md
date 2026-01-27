# 🖼️ GIF Setup Guide (New Method)

**For MoonModules WLED v14.7.1 and newer**

Transform your Prism into a custom animation display using the new built-in Image effect and PixelForge tool.

---

## 🎯 What You'll Need

* **Prism-8, 16, 32, or 64** running MoonModules v14.7.1+
* **WiFi connection** - [WiFi Setup Guide](WiFi‐Setup)
* **Computer or phone** to upload GIFs

---

## 📊 Resolution & GIF Quality

Your Prism's resolution affects how detailed GIFs will look:

| Prism Model | Resolution | GIF Quality |
|-------------|------------|-------------|
| Prism-8     | 8x8 pixels | Very basic - simple icons/patterns only |
| Prism-16    | 16x16 pixels | Basic - simple animations, pixel art |
| Prism-32    | 32x32 pixels | Good - recognizable images and animations |
| Prism-64    | 64x64 pixels | Best - detailed animations and pixel art |

💡 **Resolution matters:** Lower resolution Prisms (8x8, 16x16) work best with simple patterns, icons, and basic pixel art. Complex images or detailed GIFs will look much better on Prism-32 and Prism-64.

---

## 📋 Quick Start: Using PixelForge

PixelForge is a built-in tool that handles resizing automatically - no need to manually resize your GIFs!

### Step 1: Access PixelForge

1. 🌐 Open `http://[YOUR_PRISM_IP]` in your browser
2. ⚙️ Click **Config**
3. 📍 Scroll down and click **WLED PixelForge**

### Step 2: Upload Your GIF

1. 🌐 Find or create your GIF ([Giphy.com](https://giphy.com/) is great)
2. 📤 **Drag and drop** your GIF into the upload area, or click to browse

![Upload area in PixelForge](images/pixelforge-upload.png)

### Step 3: Crop & Adjust

1. ✂️ Click **"Match Aspect Ratio"** to fit your Prism's square format
2. 🔍 Use the **Zoom** slider to adjust framing if needed
3. 📐 PixelForge automatically resizes to your Prism's resolution

![Crop and adjust interface](images/pixelforge-crop.png)

### Step 4: Convert & Upload

1. ✏️ Change the **Filename** if desired (optional)
2. 🚀 Click **"Convert & Upload to WLED"**

![Convert and upload button](images/pixelforge-convert.png)

### Step 5: Save as Preset

Once uploaded, your GIF appears in **"Images on Device"** at the top of PixelForge.

1. 🖱️ **Right-click** on your GIF thumbnail
2. 💾 Click **"Save as Preset"**
3. ✅ Your GIF is now saved as a preset and ready to display!

![Right-click to save as preset](images/pixelforge-save-preset.png)

4. 🔙 Click **"Back to Controls"** at the bottom of the page to return to the main WLED interface

---

## 🔄 Set GIF to Play on Boot (Optional)

1. ⚙️ Go to **Config** → **LED Preferences**
2. 📜 Find **"Apply preset (x) at boot (0 uses defaults)"**
3. 🔢 Enter your preset number
4. 💾 Click **Save**

Your Prism will now boot directly to your GIF!

---

## ⚠️ CRITICAL: Storage Limits

**Your device has approximately 10MB total storage.**

### What Happens if You Exceed Storage:

- **Upload will fail** with "Not enough space" error
- Device may become **unresponsive** or **crash**
- **Factory reset may be required** to recover
- All presets, settings, and GIFs will be lost

### Best Practices:

- Monitor storage via **Config → File System**
- Keep at least **2MB free** for system stability
- Delete unused GIFs before uploading new ones
- **Do NOT exceed 8MB** of stored files

---

## 🔧 Troubleshooting

### ❌ GIF Won't Upload?
- Check file size (under 10MB total storage)
- Try a different browser
- Check WiFi connection

### ❌ GIF Not Displaying?
- Verify file uploaded successfully (Config → File System)
- Try uploading again

### ❌ GIF Looks Wrong?
- Confirm exact pixel dimensions (8x8, 16x16, 32x32, or 64x64)
- Try reducing frame rate at ezgif.com
- Simplify the animation

### ❌ Can't Access Web Interface?
- Verify Prism IP address ([WiFi Setup Guide](WiFi‐Setup))
- Check same WiFi network
- Restart your Prism

---

## 🆘 Still Need Help?

🐛 [Report an Issue](https://github.com/1liminal1/LiminalLights/issues)

---

## 🔗 Related Guides

* 📜 [Legacy GIF Setup Guide](GIF-Setup-Legacy) - For older firmware
* 🎨 [WLED Configuration](WLED-Setup) - Mix GIFs with effects
* 🏠 [Smart Home Integration](Smart-Home-Setup) - Automate displays
* 🏠 [Back to Home](Home)

---

*Enjoy your custom animations! 🎬*
