# Inventory — offline browser app

Open `index.html` in a desktop browser. The app makes no network requests and loads no remote libraries. Inventory records and settings are stored in IndexedDB; photo image bytes are saved as separate files in a user-selected folder using the browser's File System Access API. The JSON inventory stores each photo's UUID and filename, not its image bytes.

## Portable photo workflow

1. In a current Chromium-based desktop browser, select **Choose photo folder** and choose a folder on disk. Keep this folder as the app's photo library.
2. Add/replace photos. They are locally resized and converted to WebP when supported, then written as files named from the photo UUID (for example, `<uuid>.webp`) in that folder. Existing photos still in the old IndexedDB photo store are migrated to files when you choose the folder.
3. Choose **Save JSON file…** to select the main inventory JSON. It stores the item data plus photo UUIDs/filenames. The browser may ask for permission again later.
4. To move to another computer or restore after a browser reset, copy **both** `Inventory.json` and the complete photo folder. Open the app, import the JSON, then choose the copied photo folder. The UUID references match the corresponding photo files.

The browser cannot silently write files: the user must choose a folder and grant permission. File System Access API support is browser-dependent; current Chromium-based desktop browsers are the intended target. Browsers without it can still work with text data but cannot use this external-file photo workflow.

**Important:** The text-only backup deliberately omits photo references and image files. For a complete backup, keep the main JSON and photo folder together. Browser data cleanup can remove IndexedDB inventory/settings, but it does not delete the separate photo files already saved to the chosen folder.

## Icon style comparison

Expand **Compare icon styles** to see paired inline SVG and emoji buttons for the same actions. Both sets are functional and require no network resources.
