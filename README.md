# Pocket NOMAD 4.0.0 (Public Edition) ovo

An offline library, maps, a private AI helper and a survival toolkit that live on your Android phone. It keeps working when the signal doesn't. Very cash-money stuff :>

**[Download the APK](PocketNOMAD-4.0.0-public.apk)** · Android 7.0 or newer · about 44 MB

> Unofficial companion app inspired by Project N.O.M.A.D. Not affiliated with Crosstalk Solutions.

<p>
<img src="docs/screenshots/01-home.png" width="19%" alt="Home screen">
<img src="docs/screenshots/02-organizer.png" width="19%" alt="Organizer">
<img src="docs/screenshots/03-maps.png" width="19%" alt="Maps">
<img src="docs/screenshots/04-agent.png" width="19%" alt="NOMAD Agent">
<img src="docs/screenshots/05-tools.png" width="19%" alt="Toolkit">
</p>

## What's inside

- **Library:** read ZIM books offline, plus a PDF and EPUB e-reader with read-aloud
- **Maps:** offline map packs, waypoints and tracks
- **NOMAD Agent:** quick commands, survival missions, and it asks before changing anything
- **Field Manual:** first aid, water, shelter and fire, navigation, signaling, weather
- **Emergency:** ICE medical card, SOS light and whistle, SOS message
- **Organizer:** calendar, planner, tasks, notes, diary
- **Toolkit:** prepping, budget, office files, translation, security checks, radio tools and more
- **Two views:** "Simple" for the essentials, "Full" for all the bells and whistles

## Install

1. Download the APK on your phone.
2. Open it. Android will ask you to allow installs from your browser or file app.
3. Play Protect may warn you, because this isn't from the Play Store.
4. Pick Simple or Full view, and you're in.

### Add your own content (once, on Wi-Fi)

| File | What it is | Where |
|---|---|---|
| `.zim` | Offline books | download.kiwix.org |
| `.pmtiles` | Offline map region | a Protomaps extract |
| `.gguf` | On-device AI model | e.g. Qwen2.5 1.5B Instruct Q4_K_M |

## Privacy and permissions

No account needed. The assistant can run on a small on-device model. If you add your own Anthropic or OpenAI key, what you ask goes to that company. Features like web search and internet radio use the internet too.

The app can request some sensitive permissions, including **SMS (read, send, receive), contacts, phone calls, location, microphone, Bluetooth, and the list of installed apps**. It also allows unencrypted (HTTP) connections. If any of that isn't okay with you, don't grant it, or don't install.

## Check your download

SHA-256 of the APK:

    b26dd9942e04c5d5508ccf63a3a9fab520400144295bfd06fe280c7558666d4a

Signing certificate SHA-256:

    76:5E:A1:01:A5:57:20:23:7D:70:14:EF:8F:D2:E1:BA:25:C0:E1:EA:E4:95:21:49:A5:0A:F0:E2:41:BC:C6:B7

## FAQ

**Is the source code here?** No. This repo holds the app download and its docs.

**Does it replace 911?** Nope. The first-aid steps are general guidance. In an emergency, call your local emergency number first.

**Can the AI be wrong?** Yes. Double-check anything that matters, silly-geese.

**Found a bug?** [Open an issue](../../issues/new/choose). Leave out keys, phone numbers and locations, since issues are public.

## License

Apache 2.0 (see [LICENSE](LICENSE)) covers the Pocket NOMAD material by the author. Bundled third-party parts keep their own licenses, including **GPL** video code. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

Made by @SimoTheFinlandized / Paul Palazzolo uvu
