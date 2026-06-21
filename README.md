# Atari 8x8 Bitmap Code Generator

A lightweight, browser-based sprite and bitmap editor designed for retro developers (specifically Atari VCS 2600 and other 8-bit systems). 

👉 **Live Demo:** [https://kurtwoloch.github.io/atari-bitmap-tool/](https://kurtwoloch.github.io/atari-bitmap-tool/)

## Features

- **Interactive 8x8 Grid:** Easily paint or erase pixels.
- **Drag-to-Paint:** Drag your mouse or finger across the grid to draw lines and shapes quickly without individual clicks.
- **Dynamic Pixel Aspect Ratio:** Switch the display aspect ratio between:
  - **1:1** (Standard Square pixels)
  - **2:1** (Wide pixels - Atari 2600 Player Sprite standard)
  - **4:1** (Double Wide pixels - Atari 2600 stretched sprites)
  - **1:2** (Tall pixels - vertically stretched modes)
  This ensures that your sprite looks in the editor exactly as it will on a real CRT television screen!
- **Cyclic Shifting (Wrapping):** Shift the sprite **Up**, **Down**, **Left**, or **Right** with modular wrap-around, so you never lose pixels when adjusting alignment.
- **Fully Customizable Formatting:** Configure the output character for "On" pixels (default `#`), "Off" pixels (default `.`), line prefixes (default ` BITMAP "`), and line suffixes (default `"`).
- **One-Click Copy:** Easily copy the generated code to your clipboard with a beautiful responsive toast notification.
- **No Dependencies:** Completely self-contained single HTML file. Run it offline, attach it to forum posts, or host it anywhere.

## Usage

Simply open `index.html` in any browser, draw your sprite, customize your output settings if needed, and click **Copy Code**.

---

*Built with love for the AtariAge community by Kurt Woloch & Sidestepper 🦀*
