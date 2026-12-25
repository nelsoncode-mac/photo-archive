# Photo Archive User Guide

## Overview

**Photo Archive** is a paid Mac app ($29.90 · 7-day free trial included) built to rescue and archive photos, Live Photos, and videos from legacy `.photolibrary` / Photos libraries, old folders, and iCloud Photos into organized external storage you own.

Visit the product page: [nelsoncode.com/products/photo-archive/](https://nelsoncode.com/products/photo-archive/?utm_source=github&utm_medium=repo&utm_campaign=photo-archive)

## Getting Started

1. **Prepare your archive drive** — Connect a writable external drive whose volume name starts with `MPA` (for example, `MPA-Photos`). Optionally prepare a second external drive with the same suffix starting with `MPB` (for example, `MPB-Photos`) for quiet background incremental backups.
2. **Choose your source** — In the **Workspace** tab, select one of the three supported sources: **Photo Folders**, **Photos Library** (`.photoslibrary` or legacy `.photolibrary`), or **iCloud Photos**.
3. **Select what to archive** — Check the folders, libraries, or iCloud years you want to rescue. Review the pending file count and available space on your archive drive.
4. **Start archiving** — Click **Start Archive**. You can **Pause**, **Resume**, or safely cancel at any time while completed items are preserved.
5. **Browse your offline gallery** — Switch to the **Gallery** tab or click **Open Gallery** to browse by Photos, Live Photos, Videos, year, month, or camera. You can also open `index.html` on your archive drive directly in Safari on any Mac.

## What It Does / What It Does Not Do

### What It Does
- Rescues originals from legacy `.photolibrary` / Photos libraries, old folders, and iCloud Photos.
- Organizes files into `Photos/`, `LivePhotos/`, and `Videos/` sorted by capture year and month.
- Preserves paired Live Photos and real capture dates; stores undated media safely under `Unknown_Date/`.
- Skips exact duplicate files automatically so you do not waste space on repeated imports.
- Generates a self-contained offline gallery that works inside the app and in Safari.
- Supports optional low-priority background incremental backup from `MPA*` to a matching `MPB*` drive.

### What It Does Not Do
- Does not modify or delete source files while scanning or archiving.
- Does not store your archived photo collection on your Mac’s internal drive.
- Does not permanently delete items without your explicit confirmation (local cleanups move to Trash; iCloud cleanups move to Recently Deleted, recoverable for 30 days).
- Does not delete original archived files when you hide an item in the gallery.
- Does not upload your photos or metadata to any third-party cloud service.

## Tips & Troubleshooting

- **Drive does not appear in Archive Drive selector**: Ensure the drive is a writable external disk whose name starts with `MPA` (e.g., `MPA-Photos`), then click **Refresh**.
- **Slow transfer speeds**: Check the interface speed badge in the Backup window. If a drive negotiates at USB 2.0 (~40 MB/s real-world), switch to a USB 3.0 or faster cable and port.
- **iCloud Photos access denied**: Open **System Settings → Privacy & Security → Photos**, enable **PhotoArchive**, then click **Refresh** in the app.
- **Gallery index needs repair**: Use **Maintenance → Repair Index & Thumbnails** for fast incremental fixes. Reserve **Rebuild Index & Thumbnails** for full rescans.
- **Stalled iCloud downloads**: Use **Maintenance → Restart iCloud Sync Services…** to refresh background sync services without deleting any photos.

## Frequently Asked Questions (FAQ)

**Does Photo Archive delete files from my source drive?**  
No. Source drives stay read-only during scanning and archiving. Optional cleanup only runs after verification and explicit confirmation.

**Can I pause and resume a large archive?**  
Yes. You can pause and resume at any time, or cancel safely without losing completed progress.

**Can I open my archive on another Mac without Photo Archive installed?**  
Yes. Open `index.html` on the archive drive directly in Safari to browse your photos, Live Photos, and videos offline.

**Does hiding a photo in the gallery delete it?**  
No. Hiding only removes it from the default gallery view. The original file remains untouched and can be restored anytime.

**Does Photo Archive support multiple languages?**  
Yes. Both the app and the offline gallery support English and Simplified Chinese, automatically following your macOS system language.

## 7-Day Free Trial & License Activation

1. Launch Photo Archive while connected to the internet to start your **7-day free trial** automatically. All features are unlocked during the trial.
2. When you are ready to purchase, click **Buy License** in the license window or visit [nelsoncode.com/products/photo-archive/#purchase](https://nelsoncode.com/products/photo-archive/#purchase?utm_source=github&utm_medium=repo&utm_campaign=photo-archive).
3. Open **Photo Archive → License…** (or click the trial badge in the bottom-right footer), paste your `NC-PA-xxxx-xxxx-xxxx` key, and click **Activate**.
4. After activation, your paid license works completely offline on that Mac.

## More Help

- **Support & FAQ**: [nelsoncode.com/support/photo-archive/](https://nelsoncode.com/support/photo-archive/?utm_source=github&utm_medium=repo&utm_campaign=photo-archive)
- **Send Feedback**: [nelsoncode.com/feedback/](https://nelsoncode.com/feedback/?utm_source=github&utm_medium=repo&utm_campaign=photo-archive)
- **License Terms**: [nelsoncode.com/license/](https://nelsoncode.com/license/?utm_source=github&utm_medium=repo&utm_campaign=photo-archive)
- **Refund Policy**: [nelsoncode.com/refund-policy/](https://nelsoncode.com/refund-policy/?utm_source=github&utm_medium=repo&utm_campaign=photo-archive)
