# Welcome to octo-fiesta Wiki

**octo-fiesta** is a Subsonic API proxy server that transparently integrates **Deezer** and **Qobuz** as music sources. When a song is not available in your local Navidrome library, it is automatically fetched, downloaded, and served to your Subsonic-compatible client.

## 📚 Documentation

### Getting Started
- **[Repository](https://github.com/V1ck3s/octo-fiesta)** - View the source code and releases
- **[README](https://github.com/V1ck3s/octo-fiesta#readme)** - Installation and basic configuration

### Configuration Guides
- **[Getting Qobuz Credentials (User ID & Token)](Getting-Qobuz-Credentials-(User-ID-&-Token))** - How to obtain your Qobuz credentials for octo-fiesta

## ✨ Key Features

- **🎵 Multi Music Service Support** - Works with both Deezer and Qobuz for now
- **🔄 Transparent Proxy** - Acts as middleware between Subsonic clients and your Navidrome server
- **⬇️ Automatic Downloads** - Songs are downloaded on-the-fly and cached for future use
- **🎨 Full Metadata Embedding** - Complete ID3 tags and embedded cover art
- **📁 Organized Library** - Clean `Artist/Album/Track` folder structure
- **🎚️ Configurable Quality** - Choose from FLAC, Hi-Res 24-bit, or MP3 formats

## 🎧 Music Services

### Deezer
- **Quality Options:** FLAC, MP3_320, MP3_128
- **Authentication:** ARL token from browser cookies
- **Features:** Explicit content filtering

### Qobuz
- **Quality Options:** FLAC, FLAC_24_HIGH, FLAC_24_LOW, FLAC_16, MP3_320
- **Authentication:** User ID + User Auth Token from browser localStorage
- **Features:** Hi-Res audio support (24-bit/192kHz)

## 🚀 Quick Start

### Docker (Recommended)

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your settings
nano .env

# Start the container
docker-compose up -d
```

The proxy will be available at `http://localhost:5274`.

### Configuration Example

```env
# Choose your music service
MUSIC_SERVICE=Qobuz  # or Deezer

# Qobuz Configuration
QOBUZ_USER_AUTH_TOKEN=your_token_here
QOBUZ_USER_ID=your_user_id_here
QOBUZ_QUALITY=FLAC

# Or Deezer Configuration
DEEZER_ARL=your_arl_token_here
DEEZER_QUALITY=FLAC
```

## 📱 Compatible Clients

### PC
- [Aonsoku](https://github.com/victoralvesf/aonsoku)
- [Feishin](https://github.com/jeffvli/feishin)
- [Subplayer](https://github.com/peguerosdc/subplayer)
- [Aurial](https://github.com/shrimpza/aurial)

### Android
- [Tempus](https://github.com/eddyizm/tempus)
- [Substreamer](https://substreamerapp.com/)

## 🏗️ Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Subsonic       │────▶│   Octo-Fiesta    │────▶│   Navidrome     │
│  Client         │◀────│   (Proxy)        │◀────│   Server        │
└─────────────────┘     └────────┬─────────┘     └─────────────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │  Deezer/Qobuz   │
                        │      API        │
                        └─────────────────┘
```

## 📝 License

GPL-3.0 - See [LICENSE](https://github.com/V1ck3s/octo-fiesta/blob/main/LICENSE) for details
