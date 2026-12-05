# Inventory — offline browser app

Open `index.html` in a desktop browser. The app makes no network requests and loads no remote libraries. Inventory records and settings are stored in IndexedDB; photos are saved as separate image files in a user-selected folder. The JSON inventory stores each photo's UUID and filename, not image bytes.

## Portable photo workflow

1. Select **📁 Choose photo folder** and choose a folder on disk.
2. Add or replace photos. They are resized and converted to WebP when supported, then written as files named from the photo UUID in that folder. Existing photos still in the prior IndexedDB photo store are migrated when you choose the folder.
3. Choose **💾 Save JSON file…** to select the main inventory JSON. The browser may ask for permission again later.
4. To move to another computer or restore after a browser reset, copy both `Inventory.json` and the complete photo folder. Open the app, import the JSON, then choose the copied photo folder. The UUID references match the corresponding photo files.

The browser requires user selection and permission for file access. This feature is intended for current Chromium desktop browsers. A JSON file by itself does not contain photos; keep it together with the photo folder for a complete backup.

## Icons

The primary controls now use the emoji icon style consistently, including add, folder, save, import, backup, CSV, print, photo, replace, remove, and delete actions. No external icon package or network request is used.
