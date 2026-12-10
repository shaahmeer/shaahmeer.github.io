# Harbor IPTV

Developer website for the Android app [Live Tv - IPTV](https://play.google.com/store/apps/details?id=com.harbor.iptv) by Deedag Production.

## Preview

Run `python3 -m http.server 8765 --bind 127.0.0.1` from the repository root and open `http://127.0.0.1:8765/`.

## Hosting and AdMob

GitHub Pages should publish from the root of `main` in the `shaahmeer.github.io` repository. This serves the developer website at `https://shaahmeer.github.io/` and the plain-text seller record at `https://shaahmeer.github.io/app-ads.txt`.

In Play Console, set `https://shaahmeer.github.io/` as the website under the Harbor IPTV app's **Store listing contact details**. Verify that the Google Play listing shows the new website under **App support**, then check the app's verification status in AdMob. See [Google's app-ads.txt setup guide](https://support.google.com/admob/answer/9363762).
