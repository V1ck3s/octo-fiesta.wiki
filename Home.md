# Welcome to octo-fiesta Wiki

**octo-fiesta** is a Subsonic API proxy server that transparently integrates multiple music streaming providers (Deezer, Qobuz, Tidal, Yandex Music and Apple Music) as music sources. When a song is not available in your local Navidrome library, it is automatically fetched, downloaded, and served to your Subsonic-compatible client.

---

## Quick Links

| Getting Started | Configuration | Reference |
|-----------------|---------------|-----------|
| [Installation](Installation) | [Configuration](Configuration) | [API Endpoints](API-Endpoints) |
| [Compatible Clients](Compatible-Clients) | [Getting Deezer Credentials](Getting-Deezer-Credentials-(ARL-Token)) | [External ID Format](External-ID-Format) |
| [Supported Music Providers](Supported-Music-Providers) | [Getting Qobuz Credentials](Getting-Qobuz-Credentials-(User-ID-&-Token)) | [Download Structure & Metadata](Download-Structure-and-Metadata) |
| [Playlists](Playlists) | [Getting Tidal Credentials](Getting-Tidal-Credentials-(OAuth-Tokens)) | [Development & Contributing](Development-and-Contributing) |
| | [Getting Yandex Credentials](Getting-Yandex-Credentials-(OAuth-Token)) | |

---

## Features

- **Multi-Provider Architecture** - Pluggable music service system supporting Deezer, Qobuz, Tidal, Yandex Music and Apple Music
- **Transparent Proxy** - Acts as middleware between Subsonic clients and your Navidrome server
- **Seamless Integration** - Automatically searches and streams music from your configured provider
- **Automatic Downloads** - Songs are downloaded on-the-fly and cached for future use
- **External Playlist Support** - Search, discover, and download playlists with automatic M3U generation
- **Hi-Res Audio Support** - Qobuz and Tidal support up to 24-bit/192kHz FLAC
- **Full Metadata Embedding** - Downloaded files include complete ID3 tags and embedded cover art
- **Organized Library** - Configurable folder template with placeholders (`{artist}`, `{album}`, `{year}`, `{quality}`, etc.)

---

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Subsonic       │────▶│   Octo-Fiesta    │────▶│   Navidrome     │
│  Client         │◀────│   (Proxy)        │◀────│   Server        │
└─────────────────┘     └────────┬─────────┘     └─────────────────┘
                                 │
                                 ▼
                        ┌──────────────────────────────┐
                        │ Music Providers              │
                        │  - Deezer                    │
                        │  - Qobuz                     │
                        │  - Tidal                     │
                        │  - Yandex Music              │
                        │  - Apple Music               │
                        └──────────────────────────────┘
```

---

## Documentation

### Getting Started

- **[Installation](Installation)** - Docker and manual installation guides
- **[Configuration](Configuration)** - All configuration options explained
- **[Compatible Clients](Compatible-Clients)** - Tested Subsonic clients
- **[Supported Music Providers](Supported-Music-Providers)** - Provider comparison and details

### Credential Guides

- **[Getting Deezer Credentials (ARL Token)](Getting-Deezer-Credentials-(ARL-Token))** - How to obtain your Deezer ARL
- **[Getting Qobuz Credentials (User ID & Token)](Getting-Qobuz-Credentials-(User-ID-&-Token))** - How to obtain your Qobuz credentials
- **[Getting Tidal Credentials (OAuth Tokens)](Getting-Tidal-Credentials-(OAuth-Tokens))** - How to run the Tidal device login
- **[Getting Yandex Credentials (OAuth Token)](Getting-Yandex-Credentials-(OAuth-Token))** - How to obtain your Yandex OAuth token

Tidal can also go through a self-hosted [hifi-api](https://github.com/binimum/hifi-api) instance, which needs no login, see [Configuration](Configuration#self-hosted-hifi-api-instance).

Apple Music goes through a self-hosted [alacarte](https://github.com/norifm/alacarte) instance, which holds the Apple ID, see [Supported Music Providers](Supported-Music-Providers#apple-music).

### Technical Reference

- **[API Endpoints](API-Endpoints)** - Enhanced Subsonic API documentation
- **[External ID Format](External-ID-Format)** - How external content IDs work
- **[Download Structure & Metadata](Download-Structure-and-Metadata)** - File organization and embedded tags
- **[Playlists](Playlists)** - How playlists work and their limitations

### Development

- **[Development & Contributing](Development-and-Contributing)** - Developer guide and contribution process

---

## Quick Start

```bash
# Clone and configure
git clone https://github.com/V1ck3s/octo-fiesta.git
cd octo-fiesta
cp .env.example .env
nano .env  # Edit with your settings

# Start with Docker
docker-compose up -d
```

The proxy will be available at `http://localhost:5274`. Point your Subsonic client to this URL.

See [Installation](Installation) for detailed instructions.

---

## License

GPL-3.0 - See [LICENSE](https://github.com/V1ck3s/octo-fiesta/blob/main/LICENSE) for details.
