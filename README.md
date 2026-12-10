<div align="center">

<img src="screenshots/icon.png" width="96" alt="Unscroll icon" />

# Unscroll

**Count every reel you swipe. Set a daily number. Get your evenings back.**

A quiet Android app that counts real swipes in Reels, Shorts, Spotlight and TikTok, closes the feed when you hit your daily limit, and puts a gentle pause between you and the endless scroll. No account, no ads, no server.

![Platform](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)
![Price](https://img.shields.io/badge/price-free-FF6B3D)
![Ads](https://img.shields.io/badge/ads-none-F2EDE4)
![Data](https://img.shields.io/badge/data-on_your_phone-12110F)

### [⬇ Download the latest APK](https://github.com/thekirankumarv/Unscroll-releases/releases/latest)

**[tryunscroll.vercel.app](https://tryunscroll.vercel.app)** · features, every screen and a step-by-step install guide

</div>

<p align="center">
  <img src="screenshots/01-home.png" width="200" alt="Home" />
  <img src="screenshots/14-live-counter.png" width="200" alt="Live reel counter" />
  <img src="screenshots/04-limit-bedtime.png" width="200" alt="Daily limit and bedtime" />
  <img src="screenshots/18-pause-on-open.png" width="200" alt="Pause on open" />
</p>

## Contents

- [Install](#install)
- [Features](#features)
- [Supported apps](#supported-apps)
- [How counting works](#how-counting-works)
- [Screenshots](#screenshots)
- [Privacy](#privacy)
- [Updates](#updates)
- [FAQ](#faq)

## Install

1. Open the [latest release](https://github.com/thekirankumarv/Unscroll-releases/releases/latest) on your Android phone.
2. Download `Unscroll-vX.Y.Z.apk` from **Assets**.
3. Open it. If Android asks, allow **Install unknown apps** for your browser or file manager.
4. Open Unscroll, watch the short intro and pick your daily number.
5. On the **Counter is off** card, tap **Accessibility** and switch on **Unscroll**.

Needs Android 10 or newer.

If **Play Protect** suggests an *app scan*, tap **More details → Install without scanning** (or let it scan). If it warns that *this app can request access to sensitive data*, that's because Unscroll uses an accessibility service; tap **More details → Install anyway**. If it is blocked outright, open **Play Store → profile → Play Protect → ⚙ → turn off Scan apps with Play Protect**, install Unscroll, then turn it back on.

On Android 13 and newer, apps installed from outside the Play Store can't use accessibility until you allow it: tap **App info** on the same card, then **⋮ → Allow restricted settings**, and turn the service on.

## Features

### 📊 Home
- **Reels today**, big and clear, with how far your thumb travelled and the minutes you actually spent scrolling
- Progress against your **daily limit** and your **streak** of days under it
- Per-app ledger: reels and scrolling time for Instagram, YouTube, TikTok, Snapchat and Facebook
- **Last 7 days** chart, and **When you scroll**: your reels by hour of day, your worst hour and your longest sitting

### 🎯 Daily limit, in reels
- Pick 50, 100, 150, 200 or 300 reels a day, or type any number from 10 to 2,000
- See what your number means: an animated count of how many reels that is in a **month**, then a **year**, and how many hours of your year it adds up to at your pace
- A heads-up when **10 reels are left**
- Over the limit, Unscroll closes **only the reel feed**. Messages, posts and search keep working
- Raising the limit or turning it off takes a **60-second wait**, so a weak moment passes before you can undo your own rule

### 👆 Reel counter
- **Pop-up:** a small card slides in every 5, 10, 25 or 50 reels (or your own number)
- **Always on:** a little round pill at the top centre with your count, e.g. `68 / 100`, updated on every swipe

### ✋ Pause on open
- Open a feed app after a break and Unscroll asks *"Was it for something, or just a reflex?"* with a 5-second ring before **Continue** unlocks

### ⏱ Session nudge
- A tap on the shoulder after every 10, 15, 20 or 30 minutes of non-stop scrolling (or your own number). Breaks of two minutes reset it

### 🌙 Bedtime
- Choose **From** and **Until** (9 PM to 7 AM, or any time you like). Feed apps show **Lights out** until morning

### 🚫 Block Reels & Shorts
- Close the feed the moment it starts, no matter how many reels you've seen

### 🙈 Hide the Reels & Shorts tab
- Covers the feed's tab in each app's own bar colour, so it isn't one tap away. It works in Instagram, YouTube, Snapchat and Facebook Lite, where it learns which unlabelled tab is Reels

### 🏠 Home-screen widget
- Today's reels, minutes and streak, always in sight

### 🧠 The intro
- Eight short screens on how the feed hooks you: infinite scroll, variable rewards, a memory test, the yearly maths, attention span and "brain rot", each with its source

## Supported apps

| App | Feed counted | Notes |
|---|---|---|
| Instagram | Reels | Feed, stories and DMs are never counted |
| YouTube | Shorts | Normal videos and the home feed are never counted |
| TikTok | For You | The whole app is a feed |
| Snapchat | Spotlight | Chats, camera and stories are never counted |
| Facebook and Facebook Lite | Reels | News feed scrolling is never counted |

Turn any app off under **Watching**.

## How counting works

Unscroll counts **one reel each time a new video settles on screen** inside the reel feed, and nothing else. Scrolling your home feed, comments or search is not counted. It knows a new reel has started by its creator, so overlay text changing mid-video, ads and half-finished swipes aren't counted twice.

Facebook Lite shows almost nothing an app can read, so there each full swipe inside Reels counts as one.

Time is counted only while you're actually scrolling, not while a single video plays in the background.

## Screenshots

### Home and settings
<p>
  <img src="screenshots/01-home.png" width="180" alt="Home" />
  <img src="screenshots/02-trends.png" width="180" alt="Last 7 days and when you scroll" />
  <img src="screenshots/03-features.png" width="180" alt="Features" />
  <img src="screenshots/04-limit-bedtime.png" width="180" alt="Daily limit and bedtime" />
  <img src="screenshots/05-apps-updates.png" width="180" alt="Watched apps and updates" />
  <img src="screenshots/23-update.png" width="180" alt="Update available" />
</p>

### Intro
<p>
  <img src="screenshots/06-intro-open.png" width="180" alt="You opened it for one thing" />
  <img src="screenshots/07-intro-no-bottom.png" width="180" alt="It never ends" />
  <img src="screenshots/08-intro-lever.png" width="180" alt="Every swipe is a pull" />
  <img src="screenshots/09-intro-memory.png" width="180" alt="Memory test" />
  <img src="screenshots/10-intro-math.png" width="180" alt="How long do you scroll" />
  <img src="screenshots/11-intro-attention.png" width="180" alt="47 seconds" />
  <img src="screenshots/12-intro-brain-rot.png" width="180" alt="Brain rot" />
  <img src="screenshots/13-intro-set-limit.png" width="180" alt="Set your daily limit" />
</p>

### While you scroll
<p>
  <img src="screenshots/14-live-counter.png" width="180" alt="Always-on counter" />
  <img src="screenshots/15-popup-counter.png" width="180" alt="Pop-up counter" />
  <img src="screenshots/16-reels-left.png" width="180" alt="10 reels left" />
  <img src="screenshots/17-limit-reached.png" width="180" alt="Daily limit reached, Reels closed" />
  <img src="screenshots/18-pause-on-open.png" width="180" alt="Pause on open" />
  <img src="screenshots/19-session-nudge.png" width="180" alt="Session nudge" />
  <img src="screenshots/20-bedtime.png" width="180" alt="Bedtime lock" />
  <img src="screenshots/21-hide-tab.png" width="180" alt="Reels tab hidden" />
  <img src="screenshots/22-widget.png" width="180" alt="Home-screen widget" />
</p>

<sub>Screenshots use sample data and a demo feed with original artwork.</sub>

## Privacy

- Everything stays **on your phone**. No account, no server, no analytics, no database in the cloud.
- Unscroll uses Android's **accessibility service** to notice when you're in a reel feed and when a new reel appears. It reads on-screen text and view names only inside the apps you watch, keeps only the counts, and never stores or sends what was on screen.
- To colour-match the cover over a hidden tab, it reads a few pixels of the app's bar from a screenshot. The screenshot is never saved or sent.
- The only network request is the update check to GitHub, plus the download when you tap **Update now**.
- Uninstalling Unscroll deletes all its data.

## Updates

Unscroll checks this page when you open it and shows a popup with what's new. Tap **Update now** to download and install, or **Later** to be reminded tomorrow. You can also check from **You're up to date / Check for updates** at the bottom of the home screen. Your stats and settings stay as they are. Every version is listed under [Releases](https://github.com/thekirankumarv/Unscroll-releases/releases).

## FAQ

<details>
<summary><b>Is it really free?</b></summary>

Yes. No ads, no subscriptions, no in-app purchases.
</details>

<details>
<summary><b>Why does it need accessibility access?</b></summary>

It's the only way an Android app can tell that you're inside Reels or Shorts and that you swiped to a new video. Unscroll uses it only for counting, the overlays and hiding the tab, and never types, taps or reads anything outside the feed apps you watch.
</details>

<details>
<summary><b>Why isn't it on the Play Store?</b></summary>

It's distributed here on GitHub, so Android asks once for permission to install it. In-app updates come only from this page, and their checksum is verified before installing.
</details>

<details>
<summary><b>Does scrolling my normal feed count?</b></summary>

No. Only reels that start playing inside Reels, Shorts, Spotlight or TikTok's feed count.
</details>

<details>
<summary><b>The counter stopped working after an update or a restart.</b></summary>

Some phones switch accessibility services off after an update or to save battery. Open Unscroll; if it shows **Counter is off**, tap **Accessibility** and switch it back on. On Xiaomi, vivo, OPPO and similar phones, also allow Unscroll to run in the background (battery → no restrictions).
</details>

<details>
<summary><b>A banking or UPI app won't open while Unscroll is on.</b></summary>

Some payment apps refuse to run while any accessibility service is switched on. Open Unscroll and tap **Pause for a payment app**: it turns itself off in one tap, and your stats and settings stay. When you're done, tap **Accessibility** on the **Paused for a payment** card and switch Unscroll back on (Android doesn't let apps switch this on themselves). To make that quicker, turn on **Unscroll shortcut** on its Accessibility page once; then holding both volume keys switches Unscroll on or off from anywhere.
</details>

<details>
<summary><b>Can I turn a rule off when I really need to?</b></summary>

Yes, every rule can be turned off. Loosening one (turning it off, or raising your limit) takes a 60-second wait first. Tightening is instant.
</details>

