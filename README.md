# debigtech

**Escaping Big Tech — the apps and services I replaced with Linux, open source and self-hosted alternatives on my Linux PC, mini PC and Android phone.**

> **My setups:** [Linux setup](https://github.com/El3ubid/linux-setup) · [Windows setup](https://github.com/El3ubid/windows-setup)

**Jump to:** [De-Google](#de-google) · [De-Microsoft](#de-microsoft) · [De-Samsung](#de-samsung) · [More Big Tech](#more-big-tech) · [Honest exceptions](#honest-exceptions) · [Everyday apps](#everyday-apps-what-i-use) · [Patched apps (Morphe)](#patched-apps-morphe) · [Credits](#credits)

## De-Google

| Google | Replacement | Notes |
|---|---|---|
| **Android / ChromeOS** | **Linux** — [CachyOS](https://cachyos.org/) ([my setup](https://github.com/El3ubid/linux-setup)) · [Bazzite](https://bazzite.gg/) · [Fedora](https://fedoraproject.org/) · [Linux Mint](https://linuxmint.com/) · [Zorin OS](https://zorin.com/os/) — or Windows with [hardening & optimization](https://github.com/El3ubid/windows-setup) | |
| **Google Public DNS** | [Cloudflare 1.1.1.1](https://1.1.1.1/) · [AdGuard DNS](https://adguard-dns.io/) · [AdGuard Home](https://adguard.com/adguard-home.html) (self-hosted) | |
| **Google Chrome** | [Firefox](https://www.mozilla.org/firefox/) · [Zen](https://zen-browser.app/) · [Brave](https://brave.com/) · [Brave Origin](https://brave.com/origin/) (free for Linux users) · [Ardia](https://ardia.app/) (alpha, usable) · [Helium](https://helium.computer/) | |
| **Gemini** | [DeepSeek](https://chat.deepseek.com/) · [OpenCode](https://opencode.ai/) (coding agent) · [Proton Lumo](https://lumo.proton.me/) · [Duck.ai](https://duck.ai/) · [Brave Leo](https://brave.com/leo/) | |
| **Gmail** | [Proton Mail](https://proton.me/mail) · [Tuta Mail](https://tuta.com/) | |
| **Google Calendar** | [Proton Calendar](https://proton.me/calendar) · [Tuta Calendar](https://tuta.com/calendar) · [Fossify Calendar](https://f-droid.org/packages/org.fossify.calendar/) (Android) | |
| **Google Docs** | [WordCraft](https://github.com/storytold/wordcraft) · [LibreOffice](https://www.libreoffice.org/) · [ONLYOFFICE](https://www.onlyoffice.com/) · [Fossify Documents](https://f-droid.org/packages/org.fossify.documents/) (Android) | |
| **Google Maps** | Modified [Morphe](https://morphe.software/) patch — [bearinmind patches: Ungoogled Maps](https://github.com/bearinmindcat/morphe-patches) on Android (40 patches; supports MicroG-RE) · web app in browser: [OpenStreetMap](https://www.openstreetmap.org/) | |
| **Google Photos** | [Ente Photos](https://ente.io/) · [Immich](https://immich.app/) (self-hosted) | |
| **Google Play** | [Aurora Store](https://auroraoss.com/) · [F-Droid](https://f-droid.org/) · [Obtainium](https://github.com/ImranR98/Obtainium) (installs/updates APKs straight from GitHub releases) | ⚠️ Banking apps and anything needing Play Integrity can break — keep that in mind |
| **Google Search** | [SearXNG](https://docs.searxng.org/) (self-hosted) · [Brave Search](https://search.brave.com/) · [DuckDuckGo](https://duckduckgo.com/) | DuckDuckGo results come from Bing |
| **YouTube** | [Invidious](https://invidious.io/) (self-hosted) · [Materialious](https://github.com/Materialious/Materialious) (Invidious/YouTube frontend, [F-Droid](https://f-droid.org/packages/us.materialio.app/)) · [Flow / FlowTube](https://github.com/Flow-Tube/Flow-Desktop) · [StreamTube](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | |
| **Google Drive** | [Proton Drive](https://proton.me/drive) · [Tuta Drive](https://tuta.com/drive) · [Nextcloud](https://nextcloud.com/) (self-hosted) | |
| **Google Keep (notes)** | [Obsidian](https://obsidian.md/) · [Joplin](https://joplinapp.org/) · [Fossify Notes](https://f-droid.org/packages/org.fossify.notes/) · Nextcloud Notes | |
| **Google Contacts** | [Fossify Contacts](https://f-droid.org/packages/org.fossify.contacts/) · Nextcloud Contacts | |
| **Google Messages (SMS)** | [Fossify Messages](https://f-droid.org/packages/org.fossify.messages/) · [Signal](https://signal.org/) | |
| **Google Authenticator (2FA)** | [Ente Auth](https://ente.io/auth/) · [Aegis Authenticator](https://getaegis.app/) · [Proton Authenticator](https://proton.me/authenticator) | |
| **Google Password Manager** | [Proton Pass](https://proton.me/pass/) · [Bitwarden](https://bitwarden.com/) · [Vaultwarden](https://github.com/dani-garcia/vaultwarden) (self-hosted) · [KeePassXC](https://keepassxc.org/) | |
| **Google Translate** | [Proton Translate](https://translate.proton.me/) · [LibreTranslate](https://libretranslate.com/) (self-hosted) | |
| **Google Meet / Chat** | [Jitsi Meet](https://jitsi.org/) (self-hosted) · [Element / Matrix](https://element.io/) | |
| **Google Home / Assistant** | [Home Assistant](https://www.home-assistant.io/) (self-hosted) | |
| **Google News / Discover** | [FreshRSS](https://freshrss.org/) (self-hosted) · [Miniflux](https://miniflux.app/) | |
| **YouTube Music / Podcasts** | [Limusic](https://limusic.app/) · [Flow (YouTube Music)](https://github.com/Flow-Tube/Flow-Desktop) · [Navidrome](https://www.navidrome.org/) (self-hosted) · [Jellyfin](https://jellyfin.org/) · [AntennaPod](https://antennapod.org/) | |

## De-Microsoft

| Microsoft | Replacement | Notes |
|---|---|---|
| **Windows** | **Linux** — [CachyOS](https://cachyos.org/) ([my setup](https://github.com/El3ubid/linux-setup)) · [Bazzite](https://bazzite.gg/) · [Fedora](https://fedoraproject.org/) · [Linux Mint](https://linuxmint.com/) · [Zorin OS](https://zorin.com/os/) — or stay on Windows with [my hardening & optimization setup](https://github.com/El3ubid/windows-setup) | |
| **Microsoft 365 (Word, Excel, PowerPoint)** | [WordCraft](https://github.com/storytold/wordcraft) · [LibreOffice](https://www.libreoffice.org/) · [ONLYOFFICE](https://www.onlyoffice.com/) · [Fossify Documents](https://f-droid.org/packages/org.fossify.documents/) (Android) | |
| **Outlook / Hotmail** | [Proton Mail](https://proton.me/mail) · [Tuta Mail](https://tuta.com/) | |
| **OneDrive** | [Nextcloud](https://nextcloud.com/) (self-hosted) · [Proton Drive](https://proton.me/drive) · [Tuta Drive](https://tuta.com/drive) | |
| **Microsoft Edge** | [Firefox](https://www.mozilla.org/firefox/) · [Zen](https://zen-browser.app/) · [Brave](https://brave.com/) · [Brave Origin](https://brave.com/origin/) (free for Linux users) · [Ardia](https://ardia.app/) (alpha, usable) · [Helium](https://helium.computer/) | |
| **Bing / Copilot** | [SearXNG](https://docs.searxng.org/) (self-hosted) · [Brave Search](https://search.brave.com/) · [DuckDuckGo](https://duckduckgo.com/) · [DeepSeek](https://chat.deepseek.com/) · [OpenCode](https://opencode.ai/) · [Proton Lumo](https://lumo.proton.me/) · [Duck.ai](https://duck.ai/) · [Brave Leo](https://brave.com/leo/) | |
| **OneNote** | [Obsidian](https://obsidian.md/) · [Joplin](https://joplinapp.org/) · [Logseq](https://logseq.com/) | |
| **Microsoft To Do** | [Vikunja](https://vikunja.io/) (self-hosted) · [Tasks.org](https://tasks.org/) | |
| **Teams** | [Element / Matrix](https://element.io/) · [Jitsi Meet](https://jitsi.org/) (self-hosted) · [Zulip](https://zulip.com/) (self-hosted) | |
| **Microsoft Authenticator** | [Ente Auth](https://ente.io/auth/) · [Aegis Authenticator](https://getaegis.app/) | |
| **VS Code / Visual Studio** | [VSCodium](https://vscodium.com/) · [Zed](https://zed.dev/) · [Neovim](https://neovim.io/) | |
| **Skype** | [Signal](https://signal.org/) · [Element / Matrix](https://element.io/) · [Jitsi Meet](https://jitsi.org/) | |
| **PowerShell / Windows Terminal** | foot + fish on Linux (already what I use) | |

## De-Samsung

| Samsung | Replacement | Notes |
|---|---|---|
| **One UI / phone software** | Can't be replaced on Samsung hardware — debloat with [Universal Android Debloater NG](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) (ADB, no root) and swap the apps below; full switch means [GrapheneOS](https://grapheneos.org/) (Pixel only) or [LineageOS](https://lineageos.org/) | [bearinmind Morphe patches](https://github.com/bearinmindcat/morphe-patches) also cover 30+ Samsung apps (Gallery, Internet, Keyboard, Notes…) |
| **Samsung Account** | No account — keep it local and sync with [Nextcloud](https://nextcloud.com/) (self-hosted) · [Proton](https://proton.me/) · [Ente](https://ente.io/) · [Immich](https://immich.app/) | |
| **Samsung Cloud** | [Nextcloud](https://nextcloud.com/) (self-hosted) · [Proton Drive](https://proton.me/drive) · [Tuta Drive](https://tuta.com/drive) · [Ente Photos](https://ente.io/) · [Immich](https://immich.app/) | |
| **Samsung Notes** | [Obsidian](https://obsidian.md/) · [Joplin](https://joplinapp.org/) · [Fossify Notes](https://f-droid.org/packages/org.fossify.notes/) · Nextcloud Notes · [Logseq](https://logseq.com/) | |
| **Samsung Gallery** | [Fossify Gallery](https://f-droid.org/packages/org.fossify.gallery/) · [Ente Photos](https://ente.io/) · [Immich](https://immich.app/) | |
| **Samsung Calendar** | [Fossify Calendar](https://f-droid.org/packages/org.fossify.calendar/) · [Proton Calendar](https://proton.me/calendar) · [Tuta Calendar](https://tuta.com/calendar) | |
| **Samsung Messages** | [Fossify Messages](https://f-droid.org/packages/org.fossify.messages/) · [Signal](https://signal.org/) | |
| **Samsung Phone / Contacts** | [Fossify Phone](https://f-droid.org/packages/org.fossify.phone/) · [Fossify Contacts](https://f-droid.org/packages/org.fossify.contacts/) · [Nextcloud Contacts](https://nextcloud.com/) | |
| **Samsung My Files** | [MiXplorer](https://mixplorer.com/) · [Fossify File Manager](https://f-droid.org/packages/org.fossify.filemanager/) · [Material Files](https://f-droid.org/packages/me.zhanghai.android.files) | MiXplorer is my pick |
| **Samsung Internet** | [Firefox](https://www.mozilla.org/en-US/firefox/browsers/mobile/android/) · [Brave](https://brave.com/download/) · [IronFox](https://ironfoxoss.org/) · [Cromite](https://github.com/uazo/cromite) | |
| **Samsung Keyboard** | [WM Keyboard](https://wmkeyboard.app/) · [HeliBoard](https://f-droid.org/packages/helium314.keyboard/) · [FUTO Keyboard](https://keyboard.futo.org/) | WM Keyboard is my pick |
| **Quick Share / Nearby Share** | [LocalSend](https://localsend.org/) (cross-platform AirDrop / Quick Share alternative — local Wi-Fi, no account) | |
| **Samsung Pass** | [Proton Pass](https://proton.me/pass/) · [Bitwarden](https://bitwarden.com/) · [KeePassDX](https://f-droid.org/packages/com.kunzisoft.keepass.libre/) | |
| **Bixby** | [DeepSeek](https://chat.deepseek.com/) · [Proton Lumo](https://lumo.proton.me/) · [Duck.ai](https://duck.ai/) · [Brave Leo](https://brave.com/leo/) | |
| **Galaxy Store** | [Aurora Store](https://f-droid.org/packages/com.aurora.store/) · [F-Droid](https://f-droid.org/) · [Obtainium](https://github.com/ImranR98/Obtainium) | |
| **Samsung Health** | [OpenTracks](https://opentracksapp.com/) · [Gadgetbridge](https://gadgetbridge.org/) (wearables) | No real 1:1 for Galaxy Watch ECG/BP features |
| **Samsung Music / Video** | [Fossify Music Player](https://f-droid.org/packages/org.fossify.musicplayer/) · [Jellyfin](https://jellyfin.org/) (self-hosted) · [Navidrome](https://www.navidrome.org/) (self-hosted) | |
| **SmartThings** | [Home Assistant](https://www.home-assistant.io/) (self-hosted) | |

## More Big Tech

| Big Tech | Replacement | Notes |
|---|---|---|
| **Adobe Creative Cloud** | [ArtCraft](https://getartcraft.com/) apps — [PhotoCraft](https://getartcraft.com/apps/photocraft) · [LightCraft](https://getartcraft.com/apps/lightcraft) · [VectorCraft](https://getartcraft.com/apps/vectorcraft) · [DesignCraft](https://getartcraft.com/apps/designcraft) · [FilmCraft](https://getartcraft.com/apps/filmcraft) · [EffectCraft](https://getartcraft.com/apps/effectcraft) · [SoundCraft](https://getartcraft.com/apps/soundcraft) · [PdfCraft](https://getartcraft.com/apps/pdfcraft) | Photoshop, Lightroom, Illustrator, InDesign, Premiere Pro, After Effects, Audition, Acrobat |
| **CapCut** | [Concat](https://github.com/jub0t/Concat) · [concatapp.com](https://concatapp.com/) | Free, open-source video editor for Windows, macOS, Linux & Android — by [jub0t](https://github.com/jub0t) |
| **Netflix / paid streaming** | [Stremio](https://www.stremio.com/) · [VyseTV](https://vysetv.cc/) | Instead of paying for Netflix — movies, shows, anime, live TV |
| **Discord** | [Fluxer](https://fluxer.app/) | |

## Honest exceptions

Not everything has a good replacement. These are things I'm not pretending to replace:

| Exception | Reality | What I do instead |
|---|---|---|
| **DaVinci Resolve** | **Windows only in practice** — on Linux it's [community/AUR-packaged](https://wiki.archlinux.org/title/DaVinci_Resolve), and the free version can't decode H.264/H.265 or encode AAC (Studio or transcode needed). | [Concat](https://github.com/jub0t/Concat) · [FilmCraft](https://getartcraft.com/apps/filmcraft) · [Kdenlive](https://kdenlive.org/) · [Shotcut](https://shotcut.org/) |
| **Samsung Pay** | ⚠️ Not really replaceable — NFC payments are tied to the bank and phone | Use your bank's own app |

## Everyday apps (what I use)

| Category | App | Platform | Notes |
|---|---|---|---|
| **Browser** | [Ardia](https://ardia.app/) | Linux | Alpha but usable — main browser; others in the browser rows above |
| **File sharing** | [LocalSend](https://localsend.org/) | Both | Open-source AirDrop / Quick Share alternative — local network, no account, no cloud |
| **Android app store** | [Obtainium](https://github.com/ImranR98/Obtainium) | Android | Gets app updates straight from GitHub releases |
| **Download manager** | [AB Download Manager](https://abdownloadmanager.com/) · [GitHub](https://github.com/amir1376/ab-download-manager) | Linux | Desktop download manager with browser integration |
| **YouTube / Invidious frontend** | [Materialious](https://github.com/Materialious/Materialious) | Both | Material design client for YouTube & Invidious ([F-Droid](https://f-droid.org/packages/us.materialio.app/)) |
| **Twitch** | [Xtra](https://github.com/crackededed/Xtra) | Android | Twitch player/browser for Android — actively maintained fork (latest release 2026-12-29; the original AndreyAsadchy/Xtra repo is archived) |
| **Keyboard** | [WM Keyboard](https://wmkeyboard.app/) · [GitHub](https://github.com/wasi-master/wmkeyboard) | Android | Privacy-first Android keyboard — offline, 600+ languages, themes, addons |
| **Image tool** | [Image Toolbox](https://github.com/T8RIN/ImageToolbox) | Android | Advanced image editing — crop, filters, OCR, upscaling and much more |
| **File manager** | [MiXplorer](https://mixplorer.com/) | Android | Best file manager IMO (Android) |
| **App manager** | [App Manager](https://github.com/MuntashirAkon/AppManager) | Android | Full-featured package manager / viewer for Android ([F-Droid](https://f-droid.org/packages/io.github.muntashirakon.AppManager/)) |
| **Calculator** | [CalcYou](https://github.com/you-apps/CalcYou) | Android | Privacy-focused Material 3 calculator ([F-Droid](https://f-droid.org/packages/net.youapps.calcyou/)) |
| **Streaming** | [Stremio](https://www.stremio.com/) · [VyseTV](https://vysetv.cc/) | Both | Movies, shows, anime, live TV, music — instead of paying for Netflix |
| **Media player** | [mpvEx](https://github.com/marlboro-advance/mpvEx) · [VLC](https://www.videolan.org/vlc/) | Both | mpvEx = mpv-based Android player; VLC for everything else |
## Patched apps (Morphe)

> ⚠️ **Risk:** patched apps are re-signed builds from community sources — not official releases. They can break sign-in / Google Play Integrity checks, banking and DRM apps may refuse to run, and **Instagram, TikTok and X can ban accounts** for using modified clients. Use at your own risk and prefer a secondary account on those three.

| App | Patch source | Notes |
|---|---|---|
| **YouTube** | [Morphe official patches](https://github.com/MorpheApp/morphe-patches) | Ad-free, background playback, return dislikes, etc. |
| **YouTube Music** | [Morphe official patches](https://github.com/MorpheApp/morphe-patches) | |
| **Reddit** | [Morphe official patches](https://github.com/MorpheApp/morphe-patches) | |
| **X / Twitter** | [Piko](https://github.com/crimera/piko) | Patches for Twitter and NewX |
| **Instagram** | [Piko](https://github.com/crimera/piko) · [HushGram](https://github.com/SysAdminDoc/HushGram) | Hides ads, suggested posts and Reels clutter |
| **TikTok** | [bearinmind patches](https://github.com/bearinmindcat/morphe-patches) · [HushFeed](https://github.com/SysAdminDoc/HushFeed) | Feed filtering, playback and download controls |
| **Google Maps** | [bearinmind patches: Ungoogled Maps](https://github.com/bearinmindcat/morphe-patches) | 40 patches — ad/sponsored pins, offline maps, speed & Flock cameras, AMOLED black; also in De-Google |
| **Gmail · Google Photos · Google Translate · Waze** | [bearinmind patches](https://github.com/bearinmindcat/morphe-patches) | |
| **Pinterest** | [browzomje patches](https://github.com/browzomje/browzomje-patches) | The one I use — 41 patches (app v14.39–14.47): disable ads & third-party trackers, Google Engage off, pin/board/video downloads, quick save to profile, link sanitizing, hide comments/nav buttons, set pin as wallpaper |
| **Gboard** | [Gboard patches](https://github.com/jasonwu1994/Gboard-patches) | |
| **Proton Mail · Proton VPN** | [hxreborn patches](https://github.com/hxreborn/morphe-patches) | Plus Viber, BeReal, MovieBox and more |

Get [Morphe Manager](https://morphe.software) first, then add each source via *Add source* (`morphe.software/add-source?github=<owner>/<repo>`).

## Credits

None of this is my work — I just collected what I use and what replaces Big Tech. Credit goes to the people who actually build these tools. If I missed someone, open an issue/PR and I'll add them.

### ArtCraft — by [storytold](https://github.com/storytold)
- **[ArtCraft](https://getartcraft.com/)** · **[storytold/artcraft](https://github.com/storytold/artcraft)** (44.6k ★) — "the IDE for artists" and 18 open-source creative apps written in Rust:
  - [PhotoCraft](https://getartcraft.com/apps/photocraft) (Photoshop) · [LightCraft](https://getartcraft.com/apps/lightcraft) (Lightroom) · [VectorCraft](https://getartcraft.com/apps/vectorcraft) (Illustrator) · [DesignCraft](https://getartcraft.com/apps/designcraft) (InDesign) · [FilmCraft](https://getartcraft.com/apps/filmcraft) (Premiere Pro) · [EffectCraft](https://getartcraft.com/apps/effectcraft) (After Effects) · [SoundCraft](https://getartcraft.com/apps/soundcraft) (Audition) · [PdfCraft](https://getartcraft.com/apps/pdfcraft) (Acrobat) · [WordCraft](https://github.com/storytold/wordcraft) (Word)
  - …plus AniCraft, CADCraft, Craft Anything, DeckCraft, FigCraft, GridCraft, MaterialCraft, StencilCraft and TextureCraft
  - [craft-launcher](https://github.com/storytold/craft-launcher) (installer/updater) · [craft.wiki](https://craft.wiki)

### Concat — by [jub0t](https://github.com/jub0t)
- **[Concat](https://github.com/jub0t/Concat)** (30.6k ★, AGPL-3.0) · **[concatapp.com](https://concatapp.com/)** — free, open-source CapCut alternative for Windows, macOS, Linux and Android

### Morphe and patch authors
- [Morphe](https://morphe.software/), [Morphe patches](https://github.com/MorpheApp/morphe-patches) and [Morphe Manager](https://github.com/MorpheApp/morphe-manager) — the patching framework and official YouTube / YouTube Music / Reddit patches
- [bearinmind](https://github.com/bearinmindcat/morphe-patches) — Ungoogled Maps, Gmail, Google Photos, Google Translate, Waze, TikTok, Samsung apps
- [browzomje](https://github.com/browzomje/browzomje-patches) — Pinterest
- [Piko](https://github.com/crimera/piko) (crimera and contributors) — X / Twitter, NewX and Instagram
- [SysAdminDoc](https://github.com/SysAdminDoc) — HushGram (Instagram) and HushFeed (TikTok)
- [hxreborn](https://github.com/hxreborn/morphe-patches) — Proton Mail, Proton VPN and more
- [jasonwu1994](https://github.com/jasonwu1994/Gboard-patches) — Gboard

### Apps and other projects
- **Linux & desktop:** [CachyOS](https://cachyos.org/) team, [KDE](https://kde.org/), [LibreOffice](https://www.libreoffice.org/), [ONLYOFFICE](https://www.onlyoffice.com/), [Kdenlive](https://kdenlive.org/), [Shotcut](https://shotcut.org/), [VideoLAN / VLC](https://www.videolan.org/vlc/), [Caelestia](https://github.com/caelestia)
- **Browsers:** [Mozilla Firefox](https://www.mozilla.org/firefox/), [Brave](https://brave.com/), [Zen](https://zen-browser.app/), [Ardia](https://ardia.app/), [Helium](https://helium.computer/), [IronFox](https://ironfoxoss.org/), [Cromite](https://github.com/uazo/cromite) (uazo), [FUTO Keyboard](https://keyboard.futo.org/), [HeliBoard](https://github.com/HeliBorg/HeliBoard)
- **Everyday apps:** [LocalSend](https://localsend.org/) team · [Obtainium](https://github.com/ImranR98/Obtainium) (ImranR98) · [AB Download Manager](https://github.com/amir1376/ab-download-manager) (amir1376) · [Materialious](https://github.com/Materialious/Materialious) · [Xtra](https://github.com/crackededed/Xtra) (original by AndreyAsadchy, maintained by crackededed) · [WM Keyboard](https://github.com/wasi-master/wmkeyboard) (wasi-master) · [Image Toolbox](https://github.com/T8RIN/ImageToolbox) (T8RIN) · [MiXplorer](https://mixplorer.com/) (Hootan Parsa) · [App Manager](https://github.com/MuntashirAkon/AppManager) (Muntashir Al-Islam) · [CalcYou](https://github.com/you-apps/CalcYou) (you-apps) · [Stremio](https://www.stremio.com/) · [VyseTV](https://github.com/ayman700-UX/VyseTV) (ayman700-UX) · [mpvEx](https://github.com/marlboro-advance/mpvEx) (marlboro-advance) · [Flow](https://github.com/Flow-Tube/Flow-Desktop) (Flow-Tube) · [StreamTube](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) (Avaneesh Inamdar) · [Limusic](https://github.com/SimoHypers/limusic) (SimoHypers)
- **Privacy & self-hosted:** [Proton](https://proton.me/), [Tuta](https://tuta.com/), [Ente](https://ente.io/), [Signal](https://signal.org/), [Nextcloud](https://nextcloud.com/), [Immich](https://immich.app/), [Jellyfin](https://jellyfin.org/), [Navidrome](https://www.navidrome.org/), [Home Assistant](https://www.home-assistant.io/), [SearXNG](https://docs.searxng.org/), [Invidious](https://invidious.io/), [FreshRSS](https://freshrss.org/), [Miniflux](https://miniflux.app/), [LibreTranslate](https://libretranslate.com/), [AdGuard Home](https://adguard.com/adguard-home.html), [Vikunja](https://vikunja.io/), [Zulip](https://zulip.com/), [Jitsi](https://jitsi.org/), [Element](https://element.io/), [Vaultwarden](https://github.com/dani-garcia/vaultwarden)
- **Android & debloating:** [GrapheneOS](https://grapheneos.org/), [LineageOS](https://lineageos.org/), [F-Droid](https://f-droid.org/), [Aurora Store](https://auroraoss.com/), [Universal Android Debloater NG](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation), [Fossify](https://fossify.org/), [Gadgetbridge](https://gadgetbridge.org/), [OpenTracks](https://opentracksapp.com/)
