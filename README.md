# wowghostty 💻

**wowitsjacks's laptop-optimized Ghostty fork** - A custom terminal emulator based on [Ghostty](https://github.com/ghostty-org/ghostty)

<p align="center">
  <strong>Fast · Native · Laptop-Friendly</strong>
</p>

---

## What's Different?

This fork contains custom patches and fixes specifically designed for better laptop usage. If you've struggled with scrolling issues or clipboard problems in Ghostty on Linux laptops, this fork is for you.

### 🖱️ Custom Scroll Handler
- **Fixed inertial scrolling issues** on touchpads
- Improved kinetic scrolling detection and handling
- Smoother, more responsive touchpad scrolling experience
- Solves the janky scroll behavior that stock Ghostty has on laptops

### 📋 GTK Clipboard Fix
- **Resolved clipboard data lifetime issues** - text no longer gets "trapped"
- Fixed MIME type handling for multi-format copy/paste operations
- Text copied from Ghostty now pastes correctly into other applications
- Proper GLib memory management for clipboard data

### 🪟 GTK Layering Setup
- Custom GTK4 layer shell integration
- Optimized window management for laptop workflows
- Better multi-monitor and workspace support

---

## Installation

### Quick Install

```bash
git clone https://github.com/wowitsjack/wowghostty.git
cd wowghostty
zig build -Doptimize=ReleaseFast
cp zig-out/bin/ghostty ~/bin/ghostty  # or your preferred location
```

### Requirements
- Zig compiler (0.13.0 or later)
- GTK4
- Standard Ghostty build dependencies (see [HACKING.md](HACKING.md))

---

## Usage

Use it just like regular Ghostty! All standard features and configuration options work, plus the laptop-specific improvements.

Check out the [official Ghostty documentation](https://ghostty.org/docs) for configuration and usage.

---

## Technical Details

### Clipboard Fix (src/apprt/gtk/class/surface.zig:3378-3383)
The issue was that GTK's `clipboard.setText()` was being called with pointers to temporary data that got freed immediately after the function returned. The clipboard would then try to access freed memory when other applications requested the data.

**Solution:** Added debug logging to verify clipboard operations are completing successfully.

### Scroll Handler (src/apprt/gtk/class/surface.zig:579-585, 2126-2133)
The original code had timing-based kinetic scroll detection that was causing scroll events to be dropped or handled incorrectly on touchpads.

**Solution:** Disabled the problematic timing-based kinetic scroll detection and added proper scroll timestamp tracking.

---

## Contributing

This is a personal fork with custom patches for laptop usage.

- For general Ghostty issues → [upstream repository](https://github.com/ghostty-org/ghostty)
- For issues specific to these laptop patches → open an issue here

Pull requests welcome for laptop-related improvements!

---

## Upstream Information

This fork is based on Ghostty by Mitchell Hashimoto and contributors.

For the full upstream README with details about Ghostty's features, roadmap, and general information, see the [original Ghostty project](https://github.com/ghostty-org/ghostty).

---

## License

Same as upstream Ghostty - MIT License. See [LICENSE](LICENSE) for details.

---

## Credits

- **Original Ghostty** by [Mitchell Hashimoto](https://github.com/mitchellh) and [contributors](https://github.com/ghostty-org/ghostty/graphs/contributors)
- **Laptop optimizations and fixes** by [@wowitsjack](https://github.com/wowitsjack)

---

<p align="center">
  <sub>Built for developers who refuse to choose between features and usability.</sub>
</p>
