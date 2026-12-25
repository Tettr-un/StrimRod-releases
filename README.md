# StrimRod

[Download StrimRod](https://github.com/Tettr-un/StrimRod-releases/releases/latest)

[Live demo](https://tettr-un.github.io/StrimRod-releases/)

**Go live or drop a new video, and your Discord and Telegram know about it automatically.**

StrimRod is a free Windows app that watches your YouTube and Twitch channels and posts ready announcements for live streams and new YouTube videos (including optional Shorts) with links to your Telegram chats and Discord channels. It runs on your own computer with a simplified account setup and no manual API key configuration.

![Dashboard](Screen0001.png)

## What it does

- Detects your streams on **YouTube** and **Twitch** without requiring API keys for monitoring
- Announces **new YouTube videos** (and optional **Shorts**, off by default) without a YouTube API key
- Posts announcements to **Telegram** (via your own bot) and **Discord** (via webhooks), up to 7 chats/channels of each
- One combined message if you stream on both platforms at once
- Each stream and video is announced **once**, even if you restart the app
- Optional **preview image**: in Discord it appears on top, with your text and links below
- Your own text, call to action, link labels (separately for streams, videos and Shorts) and emoji
- `@everyone` / `@here` are **off by default**
- Runs from the system tray, can start with Windows
- Interface in English, Русский, Українська, Deutsch, Français, Español

## Download and install

1. Open the [**Releases**](../../releases/latest) page and download `StrimRod.exe`.
2. Run it. No installer needed.
3. Follow the setup guide: [English](#) · [Українська](#) · [Русский](#) · [Deutsch](#) · [Français](#) · [Español](#)

> **Windows warning?** The app is not signed with a paid certificate yet, so Windows SmartScreen may say “unknown publisher”.
> Click **More info → Run anyway**. You can also scan the file on VirusTotal before running it.

## Your data

- Bot tokens, webhook links and settings are stored only on your PC, encrypted with Windows’ built-in protection
- They are sent only to the services they belong to (Telegram, Discord)
- The app never asks for your account passwords
- If update checking is on, only the app’s version number is sent

## Updates

The app can tell you when a new version is out (it checks the latest release of this repository). Nothing is installed automatically: the button opens the release page.

## Русский / Українська

**RU:** StrimRod — бесплатная программа для Windows: сама замечает ваш стрим на YouTube/Twitch и новые видео на YouTube (плюс опциональные Shorts) и отправляет анонс в Telegram и Discord. Упрощённое подключение каналов без ручной настройки API-ключей. Скачайте `StrimRod.exe` на странице Releases.

**UA:** StrimRod — безкоштовна програма для Windows: сама помічає ваш стрім на YouTube/Twitch і нові відео на YouTube (плюс опціональні Shorts) та надсилає анонс у Telegram і Discord. Спрощене підключення каналів без ручного налаштування API-ключів. Завантажте `StrimRod.exe` на сторінці Releases.

## Terms of use

Free for personal, non-commercial use. Commercial use, redistribution, or custom integrations require a separate written agreement with the author.

## Ownership

Original author: Tettr. The name, branding and the application are the author’s work. Source code is not hosted in this repository.

## Contact and support

- Email: strimrod@ukr.net
- Discord: `tettr01` · Telegram: [@tettr0001](https://t.me/tettr0001)
- Found a bug? [Open an issue](../../issues) and attach `log.txt` from `%APPDATA%\StrimRod` (secrets are masked in it).
- Tips / donations: https://donatello.to/Tettr
