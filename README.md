# Bookmark Browser (Android)

Simple, valid Android WebView browser built around a single-click Bookmarklet workflow.

## Layout
1. **Bookmark button (top):** Executes your configured bookmarklet JavaScript directly on the active page.
2. **URL bar (middle):** Enter any URL (auto-adds `https://`) or search query and press Enter/Go.
3. **Page (bottom):** Full WebView with Chrome mobile User-Agent, cookies, DOM storage, JS dialogs, zoom, and hardware acceleration.

## How to Build APK on GitHub
1. Create a new repository on GitHub.
2. Extract this ZIP and upload all files (including the hidden `.github/workflows/build.yml` folder) to the repository.
3. Go to the **Actions** tab → click the latest **Build Android APK** workflow run.
4. Once finished, download **BookmarkBrowser-APK** from **Artifacts** and install `app-debug.apk`.
