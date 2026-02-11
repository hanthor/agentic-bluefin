# Check Wallpaper

How to validate a wallpaper image before packaging it for Bluefin.

## When to Use This Skill

Use this skill as the **first step** in the [wallpaper-management agent](../agents/wallpaper-management.md).
Run these checks before any packaging work begins.
If any check fails, **STOP** and report the issue to the human.

## Prerequisites

- `imagemagick` installed (`identify --version`)
- Wallpaper image file available locally

## Instructions

Run each check in order. If any check fails, stop and report.

### 1. Check for Alpha Channel

Desktop wallpapers must NOT have an alpha channel (transparency).

```bash
# Check if the image has an alpha channel
identify -verbose <image> | grep -i "alpha"

# Expected: no output (no alpha channel)
# If output contains "Alpha", the image has transparency — FAIL
```

### 2. Check Aspect Ratio

Bluefin wallpapers must be 16:9 aspect ratio.

```bash
# Get image dimensions
identify -format "%w %h" <image>

# Calculate ratio: width / height should equal 1.777... (16/9)
# Common valid resolutions:
#   3840 x 2160 (4K) ← preferred
#   2560 x 1440 (2K)
#   1920 x 1080 (Full HD) ← minimum acceptable
```

### 3. Check Minimum Resolution

```bash
# Get width
WIDTH=$(identify -format "%w" <image>)

# Minimum: 1920px wide
# Preferred: 3840px wide (4K)
if [ "$WIDTH" -lt 1920 ]; then
    echo "FAIL: Width $WIDTH is below minimum 1920px"
fi
```

### 4. Check File Format

```bash
# Get format
identify -format "%m" <image>

# Accepted: JPEG, PNG
# NOT accepted: WebP, AVIF, GIF, BMP, TIFF
# Reason: GNOME/KDE wallpaper systems expect JPEG or PNG
```

### 5. Check File Size

```bash
# Get file size in bytes
FILESIZE=$(stat -c%s <image>)

# Warning if > 10MB (might need optimization)
# Error if > 50MB (too large for distribution)
```

### 6. Check Color Space

```bash
# Verify sRGB color space
identify -format "%[colorspace]" <image>

# Expected: sRGB
# Other color spaces (CMYK, etc.) may render incorrectly
```

## Examples of Correctness

### Good: A valid wallpaper

```bash
$ identify bluefin-aurora-2027.jpg
bluefin-aurora-2027.jpg JPEG 3840x2160 3840x2160+0+0 8-bit sRGB 4.2MB

# ✅ JPEG format
# ✅ 3840x2160 (4K, 16:9)
# ✅ 8-bit sRGB color space
# ✅ 4.2MB file size
# ✅ No alpha channel (JPEG can't have one)
```

### Good: Checking a PNG wallpaper (alpha check matters)

```bash
$ identify -verbose bluefin-mountain-2027.png | grep -i alpha
# No output — no alpha channel ✅

$ identify -format "%wx%h %m %[colorspace]" bluefin-mountain-2027.png
3840x2160 PNG sRGB  ✅
```

## Anti-Patterns

### ❌ WRONG: Skipping the alpha channel check

PNGs can have alpha channels.
A wallpaper with transparency will show garbage behind transparent areas.
Always check, even if it "looks fine" in a viewer.

### ❌ WRONG: Using WebP for desktop wallpapers

```bash
# BAD — WebP is not universally supported by desktop wallpaper systems
bluefin-wallpaper.webp

# GOOD — use JPEG for photos, PNG for graphics
bluefin-wallpaper.jpg
bluefin-wallpaper.png
```

### ❌ WRONG: Accepting non-16:9 images

```bash
# BAD — 4:3 aspect ratio, will be cropped/stretched
$ identify ultrawide-photo.jpg
ultrawide-photo.jpg JPEG 2048x1536  # 4:3 — FAIL
```

### ❌ WRONG: Proceeding after a failed check

If any check fails, **do not continue** with packaging.
Report the failure to the human and wait for guidance.
The human may need to re-export, crop, or convert the image.

## References

- [GNOME Wallpaper Guidelines](https://wiki.gnome.org/Design/Wallpapers) — upstream GNOME requirements
- [ImageMagick identify command](https://imagemagick.org/script/identify.php) — tool documentation
