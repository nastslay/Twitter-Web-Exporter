# Twitter Web Exporter

A feature-rich userscript for exporting tweets, bookmarks, likes, lists, direct messages, follower/following lists, and media files directly from the Twitter (X) web app into **JSON**, **CSV**, or **HTML** formats.

## ✨ Features

* **Passive API Interception:** Automatically captures data in the background as you browse, scroll, or search on `x.com` / `twitter.com`—no API keys or developer accounts required.
* **Modular Architecture:** Enable or disable specific capture modules on the fly:
  * **Tweets & Timelines:** User Tweets, User Media, Tweet Details & Replies, Bookmarks, Likes, Home Timeline, Search Timeline, List Timeline, Community Timeline.
  * **Users & Profiles:** Followers, Following, User Details, User About Info, List Members, List Subscribers, Community Members, Retweeters.
  * **Messages:** Direct Messages (inbox & conversations).
* **Multiple Export Formats:** Export selected records to structured **JSON** (with optional full raw metadata), **CSV**, or a styled **HTML** table.
* **Bulk Media Downloader:** Download original-quality photos, videos, and GIFs packaged into a streaming `.zip` archive with customizable filename templates (e.g., `{screen_name}_{id}_{type}_{num}_{date}.{ext}`) and rate-limiting.
* **aria2 Integration:** Copy all media URLs or export a formatted `media-urls.txt` list ready for external download managers like **aria2**.
* **Local IndexedDB Storage:** Safely caches captured records in your browser's IndexedDB with support for multi-account database isolation, full database backup/restore (Export/Import DB), and live table search/sorting.
* **Customizable UI:** Floating control panel with multiple themes (System, Dark, Dracula, Cyberpunk, etc.) and multi-language support (English, Simplified/Traditional Chinese, Japanese, Indonesian).

## 🚀 Installation

To run this userscript, you need a browser extension capable of managing userscripts.

### Step 1: Install a Userscript Manager

Install one of the following extensions for your browser:

* **Chrome / Edge / Brave / Opera:** [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/)
* **Firefox:** [Violentmonkey](https://violentmonkey.github.io/) or [Tampermonkey](https://www.tampermonkey.net/)
* **Safari:** [Userscripts](https://apps.apple.com/app/userscripts/id1463298887)

> **Important Note for Chrome/Edge (Manifest V3):** Make sure **Developer Mode** is enabled in `chrome://extensions` (or `edge://extensions`) so that Tampermonkey/Violentmonkey can inject scripts into the main page context (`unsafeWindow`), which is required to intercept Twitter's XHR requests.

### Step 2: Install the Script

**Option A: Direct Install (Recommended)**

1. Open the [`Twitter Web Exporter-1.4.3.user.js`](Twitter%20Web%20Exporter-1.4.3.user.js) file in this repository.
2. Click the **Raw** button at the top right of the code view.
3. Your userscript manager will open an installation prompt—click **Install**.

**Option B: Manual Install**

1. Click your userscript manager icon in the browser toolbar and choose **Create a new script...** (or **+**).
2. Remove any default template code.
3. Copy the entire contents of [`Twitter Web Exporter-1.4.3.user.js`](Twitter%20Web%20Exporter-1.4.3.user.js) and paste it into the editor.
4. Save the script (`Ctrl + S` / `Cmd + S`).

## 📖 How to Use

1. Open [X (Twitter)](https://x.com/) and log in to your account.
2. Click the small **cat icon** peeking out on the left edge of the screen (or select **Open Control Panel** from your userscript manager menu) to open the **Web Exporter** panel.
3. Click the **gear icon (⚙️)** to enable the specific modules you want to capture (e.g., *Bookmarks*, *UserTweets*, *Followers*).
4. Browse or scroll through the relevant page on X—the counter next to the active module will increase automatically as data is captured.
5. Click the **arrow icon (`↗`)** next to a module to preview, search, and filter the captured records in a table.
6. Select the rows you want and click **Export Data** (for JSON/CSV/HTML) or **Export Media** (to download images/videos as a `.zip` or copy URLs).

## 📄 License

This project is licensed under the **MIT License** — originally created by [prin](https://github.com/prinsss/twitter-web-exporter).