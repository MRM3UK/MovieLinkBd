# MovieLinkBD CloudStream Extension

A CloudStream 3 extension for [MovieLinkBD](https://movielinkbd.com) — a Bangladeshi movie & series site with Bangla, Hindi, English, Korean, South Indian, and more content.

## Features

- 🎬 13,000+ Movies
- 📺 Series & Web Series (Bangla, Hindi, English, Korean, etc.)
- 🌐 Multiple languages: Bangla, Hindi, Hindi Dubbed, Bangla Dubbed, Dual Audio, English, Korean, Indonesian
- 🎭 Genres: Action, Thriller, Horror, Romance, and more
- 🏠 Home page categories: Recently Updated, All Movies, All Series, South Indian, Anime, Drama, Ongoing, etc.
- 🔞 Adult (18+) section
- 📥 Direct download links (480p, 720p, 1080p)
- 🔍 Search support

## Installation

### Method 1: Manual (Recommended)
1. Open CloudStream 3
2. Go to **Settings → Extensions**
3. Tap the **+** (Add Repo) button
4. Enter this repository URL or the direct `.cs3` file URL
5. Install the **MovieLinkBD** plugin

### Method 2: Direct APK/CS3 Install
1. Build the project (see below)
2. Copy the generated `.cs3` file to your device
3. In CloudStream → Extensions, tap **Install from file**

## Building from Source

### Prerequisites
- Android Studio or JDK 11+
- Gradle

### Steps
```bash
# Clone the main CloudStream extensions template
git clone https://github.com/recloudstream/cloudstream-extensions-template

# Place this folder inside the cloned repo
cp -r MovieLinkBD/ cloudstream-extensions-template/

# Build
cd cloudstream-extensions-template
./gradlew MovieLinkBD:assembleRelease
```

The `.cs3` plugin file will be in `MovieLinkBD/build/outputs/apk/release/`.

## Site URLs
The extension uses these domains (will try alternates if primary is down):
- Primary: `https://kxpudx.movielinkbd.pw`
- Mirror 2: `https://wmrxxk.movielinkbd.li`
- Official: `https://movielinkbd.to`
- Fallback: `https://movieLinkbd.one`, `.work`, `.tv`

## Content Categories

| Category | URL |
|---|---|
| Recently Updated | `/` |
| All Movies | `/type/movies` |
| All Series | `/type/series` |
| Bangla | `/language/bangla` |
| Hindi | `/language/hindi` |
| Hindi Dubbed | `/language/hindi-dubbed` |
| Bangla Dubbed | `/language/bangla-dubbed` |
| English | `/language/english` |
| Korean | `/language/korean` |
| Dual Audio | `/language/dual-audio` |
| South Indian | `/southIndian` |
| Anime | `/anime` |
| Action | `/genre/action` |
| Thriller | `/genre/thriller` |
| Horror | `/genre/horror` |
| Romance | `/genre/romance` |
| Ongoing | `/ongoing` |
| K/J/C Drama | `/drama` |
| WWE | `/category/wwe` |

## Technical Notes

- Download links use `/getLink/` endpoint with base64-encoded parameters
- Stream links use `/getWatch/` endpoint
- The extension follows redirects to resolve actual CDN/host URLs
- Supports external hosts: Google Drive, Mega, Mediafire, Pixeldrain, GoFile, 1fichier, Streamtape, DoodStream, Mixdrop

## Troubleshooting

**Site won't load?**  
Try using a VPN (the site recommends 1.1.1.1 VPN). The extension will try alternate domains automatically.

**No sound in video?**  
Use VLC Player — some files have audio encoding that requires VLC.

**Links not working?**  
The site uses obfuscated redirect links. If the primary domain is blocked, try switching to a mirror domain in extension settings.

## Disclaimer
This extension is for educational purposes. Respect copyright laws in your country.
