# How to
> [!note]
> - This change only applies to the Better xCloud app. Your device still uses the default WebView implementation.
> - Not all browsers can be selectable. If you don't see it in the list, it means that browser/version isn't supported.
> - If the app crashes on startup, open it again for a few more times and it will open the Settings so you can change the WebView.

Make sure you're using the latest version of Better xCloud app.

1. Install the WebView provider you want to use:
    - Android System WebView: [APKMirror](https://www.apkmirror.com/apk/google-inc/android-system-webview/)  
    <!-- - Chrome: [APKMirror](https://www.apkmirror.com/apk/google-inc/chrome/chrome-123-0-6312-81-release/) (you must install this version, the version on Play Store doesn't work) -->
    - [DivestOS Mulch WebView](https://divestos.org/pages/our_apps#mull)
        - 32-bit: https://gitlab.com/divested-mobile/mulch/-/raw/master/prebuilt/arm/webview.apk
        - 64-bit: https://gitlab.com/divested-mobile/mulch/-/raw/master/prebuilt/arm64/webview.apk
    - [Thorium](https://github.com/Alex313031/Thorium):
        - 32-bit: https://github.com/Alex313031/Thorium-Android/releases/download/M124.0.6367.218/SystemWebView_arm32.apk
        - 64-bit: https://github.com/Alex313031/Thorium-Android/releases/download/M124.0.6367.218/SystemWebView_arm64.apk
        - Shown as `Android System WebView...`
        - (this WebView won't work if you alread have a `com.android.webview` app on your device)

2. Open Better xCloud Android app > `Settings` > `WebView implementation` > pick the new WebView.
3. ⚠️ Close the app completly (force close) and re-open it.
4. If the app crashes on startup, open it again for a few more times and it will open the Settings so you can change the WebView.

<img width="486" alt="image" src="https://github.com/redphx/better-xcloud-android/assets/96280/119d584b-76d0-4dcc-b1b1-d201263ddeb6">

# Enable ignore-gpu-blocklist flag
This step is optional, but it may improve the performance on your device.

1. Install either Mulch or Thorium and set it as default WebView.
2. Click on `WebView DevTools`, then pick Mulch/Thorium's WebView DevTools:
   - Mulch: the one with yellow icon in screenshot
   - Thorium: select `Android System WebView` with the blue globe icon

![image](https://github.com/redphx/better-xcloud-android/assets/96280/e2be422a-d30f-426b-9039-f78ae89d52ce)

3. Switch to `Flags` tab, search for `ignore-gpu-blocklist`, then set it to `Enabled`

<img width="899" alt="image" src="https://github.com/redphx/better-xcloud-android/assets/96280/0817141d-e1d4-41bc-a1f5-b0909c7871db">

4. Force close the Better xCloud app

5. Play a game

# Found bugs/issues?
Report bugs in [issue #55](https://github.com/redphx/better-xcloud-android/issues/55) (along with [Logcat](https://www.xda-developers.com/how-to-take-logs-android/)).