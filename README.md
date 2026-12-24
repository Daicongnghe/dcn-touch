# DCN Touch: multi-touch for external touchscreens on Mac

**Your portable touchscreen only clicks on macOS? DCN Touch adds finger scrolling, pinch-to-zoom and gestures, on one touchscreen or two at once.**

[**Website**](https://daicongnghe.github.io/dcn-touch/) · [**Free 7-day trial**](https://levietdai.gumroad.com/l/dcn-touch-trial) · [**Buy**](https://levietdai.gumroad.com/l/dcn-touch) · [**Download latest**](https://github.com/Daicongnghe/dcn-touch/releases/latest)

![DCN Touch running on an external touchscreen next to a MacBook](demo-web.jpg)

---

## The problem

When you connect a USB touchscreen monitor to a Mac, macOS treats it as a basic pointing device. A tap works as a click, but finger scrolling, pinch-to-zoom, right-click and multi-finger gestures do not.

## What DCN Touch does

DCN Touch is a small menu bar app. It asks the monitor's touch controller to report multiple fingers, then turns your touches into the clicks, scrolls and keyboard shortcuts macOS already uses.

| Your fingers | Result |
|---|---|
| Tap | Click |
| Double-tap | Double-click |
| Slide one finger | Scroll, with momentum |
| Hold still for half a second | Hold the mouse button: open Dock menus, drag tabs, files and windows, select text |
| Pinch with two fingers | Zoom, in apps that support zooming |
| Tap with two fingers | Right-click |
| Swipe in from the left / right edge | Back / forward |
| Three fingers left / right | Switch desktop (Space) |
| Three fingers up / down | Mission Control / App Exposé |
| Short swipe up from the bottom edge | Show the Dock |
| Swipe down from the top-right corner | Notification Center |

Each gesture can be turned off in Settings → Gestures. Scroll speed and scroll direction can be changed there too.

Some touchscreens report phantom ("ghost") touches. DCN Touch filters them: it learns the spots where they keep appearing, ignores points that line up with a real finger or stick to the border, and only scrolls, zooms or swipes when every finger is actually moving.

The pointer is hidden while you use your fingers and returns when you use a mouse or trackpad.

## Make it yours

- **Touch effects:** a ring, a flame, an ice crystal, your own short text or your own icon appears where you touch. While you hold still, a line runs around it and fills up, then it flashes when the hold is ready. Pick the color and size; icons get their glow color automatically.
- **Drawing mode (in development):** one finger draws instead of scrolling. Palm rejection ignores a hand resting on the screen, both here and in everyday use. This part is still being developed and improved.
- **Pause touch** in one click from the menu bar.
- **Stats:** touches and touch time per screen, today and over 7 days. Stored only on your Mac.

## Two touchscreens at once

With a 2-screen license, DCN Touch can handle **two touchscreens at the same time**, each one mapped to its own display.

## Other details

- **Signed with a Developer ID and notarized**, so macOS opens it without a security warning.
- **Calibration** from the menu if touches land slightly off target.
- **Updates from the menu**, keeping your license and calibration.
- Interface in **English and Vietnamese**.

## Compatibility

**Touchscreens we have tested:**
- Arzopa A1t
- Sculptor MF156LR

Other touchscreens that use a standard USB multi-touch controller may also work, but we cannot promise it. Please try the free trial with your own screen before buying. If your screen does not work, [email us](mailto:Daicongnghe2025@gmail.com) the model name.

**Requirements**
- macOS 13 Ventura or later, on Apple silicon or Intel
- The touchscreen connected for both video and USB touch: a full-featured USB-C cable, or HDMI plus a USB cable for touch
- DCN Touch does not add touch to a MacBook's built-in display.

## Install

1. Download `DCNTouch-vX.X.dmg` from the [trial page](https://levietdai.gumroad.com/l/dcn-touch-trial) or the [latest release](https://github.com/Daicongnghe/dcn-touch/releases/latest).
2. Open it and drag **DCN Touch** into **Applications**.
3. Open DCN Touch from Applications. A hand icon appears in the menu bar.
4. Turn on the two permissions macOS asks for, under **System Settings → Privacy & Security**:
   - **Accessibility**, so touches can be turned into clicks, scrolls and gestures;
   - **Input Monitoring**, so the app can read the touch controller.

DCN Touch then starts automatically when you log in. To remove it, choose **Uninstall DCN Touch…** from the hand menu.

## Pricing

| | |
|---|---|
| **Free trial** | 7 days, all features, including two screens |
| **1 screen** | US$12, one-time payment |
| **2 screens** | US$29, one-time payment |

Payments and refunds are handled by Gumroad. Each license (seat) can be activated on one Mac. Reinstalling on the same Mac does not use another activation.

## Privacy

DCN Touch processes touch input on your Mac only. It does not record your screen or keyboard and does not include analytics or advertising code.

The app connects to the internet for two purposes:

- **Updates:** it downloads a version file from this GitHub repository.
- **License activation and renewal** (Gumroad keys only): it sends your license key and a machine code generated from your Mac's hardware ID to our license server. The server checks the key with Gumroad and stores only a one-way fingerprint of the key (not the key itself), the machine codes activated with it, the license type, first and last check dates, and a partly hidden purchase email (for example `ab***@gmail.com`). Our hosting provider, Cloudflare, handles your IP address to deliver these requests; we do not store it. The license renews about every 7 days and keeps working for up to 14 days offline.

To have your activation data deleted, email us. Full details: [Privacy Policy](https://daicongnghe.github.io/dcn-touch/privacy.html).

## FAQ

**Will it work with my touchscreen?**
It works with the models listed above. Other models may work. The free trial is the best way to check.

**Do apps receive real multi-touch?**
No. Apps receive the same clicks, scrolls, zoom and keyboard actions a mouse or trackpad would send, which is why most apps work without setup.

**I have a new Mac.**
Reply to your purchase email and we will move your license.

**Touches are slightly off.**
Hand icon → *Calibrate touch…*

## Support

Email **Daicongnghe2025@gmail.com**. Attaching the log (hand icon → *Open log*) helps us help you.

## Disclaimer

DCN Touch is an independent product by Viet Dai Le (Đại Công Nghệ). It is not affiliated with, sponsored by or endorsed by Apple Inc., Arzopa, Sculptor or any touchscreen manufacturer. Apple, Mac, MacBook, macOS, Mission Control, Exposé and Safari are trademarks of Apple Inc. Other product names are trademarks of their respective owners and are used only to describe compatibility.

The software is provided "as is", without warranty of any kind, to the extent permitted by applicable law. This does not limit any rights you have under consumer protection law. Full terms: [License Agreement](https://daicongnghe.github.io/dcn-touch/terms.html).

---

*This repository hosts the DCN Touch website and release downloads. The app's source code is not published here.*
