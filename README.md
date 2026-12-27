# Nightreel

**Watch the videos in your own Telegram channels and groups, on your phone and your TV.**

![Nightreel on a TV and a phone](pictures/hero.png)

Nightreel turns the channels and groups you pick into a tidy video library, with series, seasons, pictures and a place to carry on watching. You sign in with your own Telegram account. The app has no videos of its own.

*The pictures on this page are demo mockups. Every title and picture in them is made up.*

## Download

| Device | File |
|---|---|
| Android phone (64-bit) | [Nightreel-phone.apk](https://github.com/spyronixtechsolutions/nightreel/releases/latest/download/Nightreel-phone.apk) |
| Android TV or Google TV | [Nightreel.apk](https://github.com/spyronixtechsolutions/nightreel/releases/latest/download/Nightreel.apk) |

You need Android 8 or newer and a Telegram account. These links always give the latest version. [All versions](https://github.com/spyronixtechsolutions/nightreel/releases)

## What it does

- **Series and seasons.** File names such as `Show.S01E02.1080p.mkv` become seasons and episodes.
- **One card per title.** Copies in 4K, 1080p and 720p are put together, and you choose the quality.
- **Carry on watching.** Nightreel remembers where you stopped, also when you switch to another quality.
- **Search.** It finds titles, file names and captions, with the words in any order.
- **Browse.** Filter by movies, series, videos or genre, and sort by latest, popular or top rated.
- **Downloads.** Save a video on your phone to watch without internet, over Wi-Fi only if you like.
- **Watchlist and history.** Keep videos for later and find what you watched.
- **Play a link.** Paste a direct link to an MP4, MKV, WebM, HLS or DASH video.

![Browse, a series, search and downloads on a phone](pictures/phone.png)

## Made for the remote

On a TV everything works with the arrow keys and OK. The menu stays out of the way until you go to it.

![A series page on a TV](pictures/tv-series.png)

The player starts without fetching the whole file first. It has subtitles, audio tracks, speed, picture size, a lip sync setting and the next episode.

![The player on a TV](pictures/tv-player.png)

## Getting started

1. Open the download link on your device and install the file. Android asks once whether it may install apps from this source.
2. Open Nightreel and sign in to Telegram, with the QR code or your phone number.
3. Choose the channels and groups you want to see. You can change this at any time under **More**.

For a TV, open the TV link in a browser app on the TV, or copy the file over with a USB stick.

**Updates:** Nightreel tells you when a new version is ready and can install it for you. Your sign-in, watchlist and downloads stay.

## Privacy

- Your sign-in, watchlist and history stay on your device. Videos come straight from Telegram.
- Only the channels and groups you choose are shown. Private chats are never read.
- To find genres, Nightreel sends the titles of films and series to Cinemeta, a public film catalogue. You can switch this off under **More**.
- Nightreel uses Google Firebase for update notices and messages. Through it, the maker can also switch the app off.
- Telegram's own sponsored messages can appear in channels, as Telegram asks of apps like this one.

## Questions

**I see no videos.** Open **More**, choose your channels, and check that they contain video posts.

**A video keeps stopping.** Large files need a fast connection. Choose a lower quality if there is one.

**Something is wrong.** [Open an issue](https://github.com/spyronixtechsolutions/nightreel/issues) and say which device and version you have. The version is at the bottom of **More**. Please leave out phone numbers, sign-in codes and private channel names.

## Please use it fairly

Use Nightreel only for videos you have the right to watch. It is an unofficial app that uses the Telegram API, and it is not made by or connected to Telegram.

## Built with

[TDLib](https://github.com/tdlib/td) (Boost), [tdl-coroutines](https://github.com/g000sha256/tdl-coroutines) (Apache 2.0), [AndroidX Media3](https://github.com/androidx/media) (Apache 2.0), [nextlib](https://github.com/anilbeesetti/nextlib) with FFmpeg (GPL 3.0), [libVLC](https://code.videolan.org/videolan/libvlc-android) (LGPL 2.1), [OkHttp](https://github.com/square/okhttp), [Coil](https://github.com/coil-kt/coil) and [ZXing](https://github.com/zxing/zxing) (Apache 2.0), [Lucide](https://lucide.dev) icons (ISC) and the [Inter](https://rsms.me/inter/) typeface (OFL 1.1).
