# CalcPro SC-500 PWA

## Project files
- `index.html` — calculator interface and calculation engine
- `manifest.webmanifest` — installable app metadata
- `sw.js` — offline service worker and cache
- `icons/` — app icons

## Run locally
A PWA must be served from `localhost` or a secure HTTPS website. Opening `index.html` directly with `file://` will not enable installation or service-worker offline support.

### Easiest option: Visual Studio Code
1. Extract the ZIP.
2. Open the `calcpro_sc500_pwa` folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and choose **Open with Live Server**.
5. Visit the local address shown (usually `http://127.0.0.1:5500`).

## Publish for installation on phones and other computers
1. Upload the entire contents of this folder to a static web host that provides HTTPS.
2. Keep the folder structure unchanged. `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` must be at the same site root.
3. Open the HTTPS website on the target device.
4. Android/desktop Chromium browsers: use the browser's **Install app** option or the in-app Install button when it appears.
5. iPhone/iPad: open the HTTPS site in Safari, tap **Share**, then **Add to Home Screen**.

## Important notes
- Calculation history, memory, theme, angle mode, and previous answer are stored in the browser's local storage on that device.
- This data does not automatically sync between devices. Clearing browser/site data may erase it.
- Offline use becomes available after the app has been opened online once and the service worker has completed installation.
- Use HTTPS for public hosting. Service workers do not work from an ordinary `file://` path.
- This is a PWA, not an APK or Windows EXE installer. It installs through a supported browser.
