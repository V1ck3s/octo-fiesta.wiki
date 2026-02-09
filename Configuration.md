# Configuration

This page documents all configuration options for octo-fiesta.

Configuration can be done via:
- **Environment variables** (recommended for Docker)
- **`appsettings.json`** (for manual installation)

---

## General Settings

### Subsonic Server

| Setting | Env Variable | Description | Default |
|---------|--------------|-------------|---------|
| `Subsonic:Url` | `SUBSONIC_URL` | URL of your Navidrome/Subsonic server | *required* |
| `Subsonic:MusicService` | `MUSIC_SERVICE` | Music provider to use: `Deezer`, `Qobuz`, or `SquidWTF` | `SquidWTF` |
| `Subsonic:AutoUpgradeQuality` | `AUTO_UPGRADE_QUALITY` | Re-download existing MP3 tracks as FLAC when higher quality is available | `false` |

### Library

| Setting | Env Variable | Description | Default |
|---------|--------------|-------------|---------|
| `Library:DownloadPath` | `DOWNLOAD_PATH` | Directory where downloaded songs are stored | *required* |

### External Playlists

| Setting | Env Variable | Description | Default |
|---------|--------------|-------------|---------|
| `Subsonic:EnableExternalPlaylists` | `ENABLE_EXTERNAL_PLAYLISTS` | Enable/disable external playlist support | `true` |
| `Subsonic:PlaylistsDirectory` | `PLAYLISTS_DIRECTORY` | Directory name where M3U playlist files are created | `playlists` |

**How external playlists work:**

1. Search for playlists from Deezer or Qobuz using the global search in your Subsonic client
2. When you "star" (favorite) a playlist, octo-fiesta automatically downloads all tracks
3. An M3U playlist file is created in `{DownloadPath}/playlists/` with relative paths to downloaded tracks
4. Individual tracks are added to the M3U as they are played or downloaded

See [Playlists](Playlists) for more details and known limitations.

> **Note**: Due to client-side filtering, playlists from streaming providers may not appear in the "Playlists" tab of some clients, but will show up in global search results. SquidWTF with Qobuz backend does not support playlists due to API limitations (Tidal backend supports playlists).

---

## Deezer Settings

| Setting | Env Variable | Description | Default |
|---------|--------------|-------------|---------|
| `Deezer:Arl` | `DEEZER_ARL` | Your Deezer ARL token | *required if using Deezer* |
| `Deezer:ArlFallback` | `DEEZER_ARL_FALLBACK` | Backup ARL token if primary fails | *optional* |
| `Deezer:Quality` | `DEEZER_QUALITY` | Preferred audio quality | *auto (highest available)* |

### Deezer Quality Options

| Value | Description | Requirements |
|-------|-------------|--------------|
| `FLAC` | Lossless FLAC (CD quality, 16-bit/44.1kHz) | Deezer Premium/HiFi |
| `MP3_320` | MP3 320 kbps | Deezer Premium |
| `MP3_128` | MP3 128 kbps | Any account |

If not specified, octo-fiesta will automatically use the highest quality available for your account.

### Getting Deezer Credentials

See the [Getting Deezer Credentials (ARL Token)](Getting-Deezer-Credentials-(ARL-Token)) guide.

---

## Qobuz Settings

| Setting | Env Variable | Description | Default |
|---------|--------------|-------------|---------|
| `Qobuz:UserAuthToken` | `QOBUZ_USER_AUTH_TOKEN` | Your Qobuz User Auth Token | *required if using Qobuz* |
| `Qobuz:UserId` | `QOBUZ_USER_ID` | Your Qobuz User ID | *required if using Qobuz* |
| `Qobuz:Quality` | `QOBUZ_QUALITY` | Preferred audio quality | *auto (highest available)* |

### Qobuz Quality Options

| Value | Description | Requirements |
|-------|-------------|--------------|
| `FLAC_24_HIGH` | Hi-Res 24-bit high quality (up to 24-bit/192kHz) | Qobuz Sublime/Studio |
| `FLAC_24_LOW` | Hi-Res 24-bit standard quality (up to 24-bit/96kHz) | Qobuz Sublime/Studio |
| `FLAC` | Standard FLAC (CD quality, 16-bit/44.1kHz) | Qobuz Premium+ |
| `FLAC_16` | FLAC 16-bit | Qobuz Premium+ |
| `MP3_320` | MP3 320 kbps | Any account |

If not specified, octo-fiesta will automatically use the highest quality available for your account.

### Getting Qobuz Credentials

See the [Getting Qobuz Credentials (User ID & Token)](Getting-Qobuz-Credentials-(User-ID-&-Token)) guide.

---

## SquidWTF Settings

SquidWTF is a third-party service that provides access to Qobuz and Tidal catalogs without requiring personal credentials. Perfect for trying out octo-fiesta without setting up provider accounts.

| Setting | Env Variable | Description | Default |
|---------|--------------|-------------|---------|
| `SquidWTF:Source` | `SQUIDWTF_SOURCE` | Backend to use: `Qobuz` or `Tidal` | `Qobuz` |
| `SquidWTF:Quality` | `SQUIDWTF_QUALITY` | Preferred audio quality | *auto (highest available)* |
| `SquidWTF:InstanceTimeoutSeconds` | `SQUIDWTF_INSTANCE_TIMEOUT` | Timeout in seconds before switching to next instance (Tidal only) | `5` |

### Instance Failover (Tidal only)

When using the Tidal backend, octo-fiesta automatically loads a list of available API instances from a remote source. If the current instance doesn't respond within the configured timeout, it automatically switches to the next available instance. This ensures high availability even when some instances are slow or unavailable.

- The working instance is remembered for the lifetime of the application
- If an instance becomes slow again, it will automatically switch to another one
- Instance list is fetched at startup from the community-maintained registry

### SquidWTF Quality Options

**For Qobuz backend:**

| Value | Description |
|-------|-------------|
| `27` | FLAC 24-bit/192kHz |
| `7` | FLAC 24-bit/96kHz |
| `6` | FLAC 16-bit/44kHz |
| `5` | MP3 320 kbps |

**For Tidal backend:**

| Value | Description |
|-------|-------------|
| `HI_RES_LOSSLESS` | FLAC 24-bit/192kHz |
| `LOSSLESS` | FLAC 16-bit/44kHz |
| `HIGH` | AAC 320 kbps |
| `LOW` | AAC 96 kbps |

---

## Configuration Examples

### Docker with SquidWTF (easiest)

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=SquidWTF
SQUIDWTF_SOURCE=Qobuz
SQUIDWTF_QUALITY=27
```

### Docker with Qobuz

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=Qobuz
QOBUZ_USER_AUTH_TOKEN=your_token_here
QOBUZ_USER_ID=your_user_id_here
QOBUZ_QUALITY=FLAC_24_HIGH
```

### Docker with Deezer

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=Deezer
DEEZER_ARL=your_arl_token_here
DEEZER_ARL_FALLBACK=optional_backup_token
DEEZER_QUALITY=FLAC
```

### appsettings.json (full example)

```json
{
  "Subsonic": {
    "Url": "http://your-navidrome-server:4533",
    "MusicService": "Qobuz",
    "AutoUpgradeQuality": false,
    "EnableExternalPlaylists": true,
    "PlaylistsDirectory": "playlists"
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
  },
  "SquidWTF": {
    "Source": "Qobuz",
    "Quality": "27",
    "InstanceTimeoutSeconds": 5
  }
}
```

---

## Environment Variable Naming

When using environment variables, the naming convention is:
- Replace `:` with `__` (double underscore)
- Use uppercase

Examples:
| appsettings.json | Environment Variable |
|------------------|---------------------|
| `Subsonic:Url` | `SUBSONIC_URL` or `Subsonic__Url` |
| `Subsonic:MusicService` | `MUSIC_SERVICE` or `Subsonic__MusicService` |
| `Library:DownloadPath` | `DOWNLOAD_PATH` or `Library__DownloadPath` |

The short form (e.g., `MUSIC_SERVICE`) is mapped in `docker-compose.yml` for convenience.
