# How to
> [!note]
> - This change only applies to the Better xCloud app. Your device still uses the default WebView implementation.
> - Not all browsers can be selectable. If you don't see it in the list, it means that browser/version isn't supported.

1. Install the WebView provider you want to use:
    - Android System WebView: [APKMirror](https://www.apkmirror.com/apk/google-inc/android-system-webview/)  
    - Chrome: [APKMirror](https://www.apkmirror.com/apk/google-inc/chrome/chrome-123-0-6312-81-release/) (you must install this version, the version on Play Store doesn't work)
2. Open Better xCloud Android app > `Settings` > `WebView implementation` > pick the new WebView.
3. ⚠️ Close the app completetly (force close) and re-open it.
4. If the app crashes on startup, open it again for a few more times and it will open the Settings so you can change the WebView.

![telegram-cloud-photo-size-5-6084524231321828069-x](https://github.com/redphx/better-xcloud-android/assets/96280/dde820df-8db0-44ff-a28d-e1b089755687)

# Chrome WebView problems
- If the app crashes on startup, open the Chrome app in the background and try again.
- Not all Chrome versions supports WebView. You must install the one I share above. You may need to uninstall the one in your device first.

# Found bugs/issues?
Report bugs in [issue #55](https://github.com/redphx/better-xcloud-android/issues/55) (along with [Logcat](https://www.xda-developers.com/how-to-take-logs-android/)).