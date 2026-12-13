# Installation

This guide covers all installation methods for octo-fiesta.

## Requirements

- A running Subsonic-compatible server (developed and tested with [Navidrome](https://www.navidrome.org/))
- Credentials for at least one music provider, unless you use YouTube Music, which needs none:
  - **Deezer**: ARL token from browser cookies ([see guide](Getting-Deezer-Credentials-(ARL-Token)))
  - **Qobuz**: User ID + User Auth Token from browser localStorage ([see guide](Getting-Qobuz-Credentials-(User-ID-&-Token)))
  - **Tidal**: OAuth device login, no token to copy ([see guide](Getting-Tidal-Credentials-(OAuth-Tokens))), or the address of a self-hosted [hifi-api](https://github.com/binimum/hifi-api) instance
  - **Yandex Music**: OAuth token ([see guide](Getting-Yandex-Credentials-(OAuth-Token)))
  - **Apple Music**: a running [alacarte](https://github.com/norifm/alacarte) instance signed in to your Apple ID, and the token of its octo-fiesta integration ([see guide](Getting-Apple-Music-Credentials-(alacarte-Token)))
- Docker and Docker Compose (recommended) **or** [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) for manual installation

---

## Docker Installation (Recommended)

The easiest way to run octo-fiesta is with Docker Compose.

### Step 1 - Create your environment file

```bash
cp .env.example .env
```

### Step 2 - Edit the `.env` file

Configure your settings:

```bash
# Navidrome/Subsonic server URL
# localhost would be the octo-fiesta container itself, so use the Navidrome container name or the host IP
SUBSONIC_URL=http://your-navidrome-server:4533

# Path where downloaded songs will be stored on the host
DOWNLOAD_PATH=./downloads

# Music service provider (Deezer, Qobuz, Tidal, Yandex, AppleMusic or YouTubeMusic, default: YouTubeMusic)
MUSIC_SERVICE=Deezer

# === External Playlists (optional) ===
ENABLE_EXTERNAL_PLAYLISTS=true  # Enable/disable playlist support (default: true)
PLAYLISTS_DIRECTORY=playlists    # Directory name for M3U files (default: playlists)

# === Folder Template (optional) ===
# FOLDER_TEMPLATE={artist}/[{year}] {album} ({quality})/{track} - {title}

# === Qobuz Configuration (if using Qobuz) ===
QOBUZ_USER_AUTH_TOKEN=your-qobuz-token
QOBUZ_USER_ID=your-qobuz-user-id
QOBUZ_QUALITY=FLAC  # FLAC, FLAC_24_HIGH, FLAC_24_LOW, FLAC_16, MP3_320

# === Deezer Configuration (if using Deezer) ===
DEEZER_ARL=your-deezer-arl-token
DEEZER_QUALITY=FLAC  # FLAC, MP3_320, MP3_128

# === Tidal Configuration (if using Tidal) ===
# Tokens come from the device login, run once: docker compose run --rm octo-fiesta --tidal-login
TIDAL_TOKEN_STORE=/config/tidal-tokens.json
TIDAL_QUALITY=LOSSLESS  # HI_RES_LOSSLESS, LOSSLESS, HIGH, LOW
# Or go through a self-hosted hifi-api instance, which needs no login
# TIDAL_HIFI_API_URL=http://hifi-api:8000

# === Yandex Configuration (if using Yandex) ===
YANDEX_OAUTH_TOKEN=your-yandex-oauth-token
YANDEX_QUALITY=FLAC  # FLAC, MP3_320, AAC_256, AAC_192, MP3_192, AAC_64

# === Apple Music Configuration (if using AppleMusic) ===
# alacarte's music folder must also be mounted in octo-fiesta, at the path below
APPLE_MUSIC_ALACARTE_URL=http://alacarte-web:7373
APPLE_MUSIC_API_TOKEN=token-from-alacarte-integrations
APPLE_MUSIC_ALACARTE_MUSIC_PATH=/alacarte-music
```

See the [Configuration](Configuration) page for detailed explanations of all settings.

### Step 3 - Start the container

```bash
docker-compose up -d
```

The proxy will be available at `http://localhost:5274`.

> **Using Tidal?** Run the device login once before starting the container, so the token store is populated.
>
> ```bash
> docker compose run --rm octo-fiesta --tidal-login
> ```

### Step 4 - Configure your Subsonic client

Point your Subsonic client to `http://localhost:5274` instead of your Navidrome server directly.

> **Important**: Make sure the `DOWNLOAD_PATH` points to a directory that Navidrome can scan, so downloaded songs appear in your library.

### Updating

To update to the latest version:

```bash
docker-compose pull
docker-compose up -d
```

### Verifying the image

Every image on `ghcr.io/v1ck3s/octo-fiesta` is built by the repository's GitHub Actions workflow, which signs its build provenance with [Sigstore](https://www.sigstore.dev/). The signature names the repository, the commit and the workflow run the image comes from, so an image built anywhere else fails the check. With the [GitHub CLI](https://cli.github.com/):

```bash
gh attestation verify oci://ghcr.io/v1ck3s/octo-fiesta:latest --owner V1ck3s
```

Replace `latest` with the tag you run, such as a version or `dev`. Images published before the signing was added have no provenance and fail the check.

---

## Manual Installation

If you prefer to run octo-fiesta without Docker.

### Step 1 - Clone the repository

```bash
git clone https://github.com/V1ck3s/octo-fiesta.git
cd octo-fiesta
```

### Step 2 - Restore dependencies

```bash
dotnet restore
```

### Step 3 - Configure the application

Edit `octo-fiesta/appsettings.json`:

```json
{
  "Subsonic": {
    "Url": "http://your-navidrome-server:4533",
    "MusicService": "Qobuz"
  },
  "Library": {
    "DownloadPath": "./downloads"
  },
  "Qobuz": {
    "UserAuthToken": "your-qobuz-token",
    "UserId": "your-qobuz-user-id",
    "Quality": "FLAC"
  },
  "Deezer": {
    "Arl": "your-deezer-arl-token",
    "ArlFallback": "",
    "Quality": "FLAC"
  }
}
```

See the [Configuration](Configuration) page for detailed explanations of all settings.

### Step 4 - Run the server

```bash
cd octo-fiesta
dotnet run
```

The proxy will start on `http://localhost:5274` by default.

### Step 5 - Configure your Subsonic client

Point your Subsonic client to `http://localhost:5274` instead of your Navidrome server directly.

### Running as a service (Linux)

To run octo-fiesta as a systemd service:

1. Create a service file `/etc/systemd/system/octo-fiesta.service`:

```ini
[Unit]
Description=Octo-Fiesta Subsonic Proxy
After=network.target

[Service]
Type=simple
User=your-user
WorkingDirectory=/path/to/octo-fiesta/octo-fiesta
ExecStart=/usr/bin/dotnet run
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

2. Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable octo-fiesta
sudo systemctl start octo-fiesta
```

3. Check status:

```bash
sudo systemctl status octo-fiesta
```

---

## Verifying Installation

When octo-fiesta starts successfully, you should see a startup validation message:

```
========================================
       octo-fiesta starting up...       
========================================

  Music Service: Deezer
  Subsonic URL: http://localhost:4533
  Download Path: ./downloads
  
  Deezer ARL: deed****
  Deezer Quality: auto (highest available)

========================================
       Startup validation complete      
========================================
```

If there are configuration errors, they will be displayed with helpful messages.

---

## Next Steps

- [Configuration](Configuration) - Detailed configuration options
- [Compatible Clients](Compatible-Clients) - List of tested Subsonic clients
- [Supported Music Providers](Supported-Music-Providers) - Provider-specific information
