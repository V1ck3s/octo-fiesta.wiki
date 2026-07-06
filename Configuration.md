# Configuration

This page documents all configuration options for octo-fiesta.

Configuration can be done via:
- **`.env` file** used with the provided `docker-compose.yml` (recommended for Docker)
- **`appsettings.json`** (for manual installation)

> **Note**: The environment variable names documented on this page (e.g. `MUSIC_SERVICE`, `SUBSONIC_URL`) are meant to be used in a **`.env` file** alongside the provided `docker-compose.yml`. The compose file maps them to the format ASP.NET Core expects. If you set environment variables directly (e.g. in a custom `environment:` block or via `export`), you must use the `Section__Key` format instead (e.g. `Subsonic__MusicService`, `Subsonic__Url`). See [Environment Variable Naming](#environment-variable-naming) for details.

---

## General Settings

### Subsonic Server

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `Subsonic:Url` | `SUBSONIC_URL` | URL of your Navidrome/Subsonic server | *required* |
| `Subsonic:MusicService` | `MUSIC_SERVICE` | Music provider to use: `Deezer`, `Qobuz`, `SquidWTF`, or `Yandex` | `SquidWTF` |
| `Subsonic:AutoUpgradeQuality` | `AUTO_UPGRADE_QUALITY` | Re-download existing MP3 tracks as FLAC when higher quality is available | `false` |
| `Subsonic:FolderTemplate` | `FOLDER_TEMPLATE` | Template for organizing downloaded files into folders | `{artist}/{album}/{track} - {title}` |
| `Subsonic:DisableLibraryScan` | `DISABLE_LIBRARY_SCAN` | Skip triggering a Subsonic library scan after a download completes | `false` |

### Folder Template

The `FOLDER_TEMPLATE` setting controls how downloaded files are organized on disk. The template uses placeholders that are replaced with actual metadata from each track.

**Available placeholders:**

| Placeholder | Description | Example | Fallback |
|-------------|-------------|---------|----------|
| `{artist}` | Album artist (or track artist if no album artist) | `Radiohead` | — |
| `{album}` | Album name | `OK Computer` | — |
| `{title}` | Track title | `Karma Police` | — |
| `{track}` | Track number, zero-padded | `06` | *(empty string)* |
| `{disc}` | Disc number | `1` | `Unknown` |
| `{year}` | Release year | `1997` | `Unknown` |
| `{genre}` | Music genre | `Alternative` | `Unknown` |
| `{quality}` | Downloaded quality (e.g. `FLAC`, `MP3_320`) | `MP3_128` | `Unknown` |

**Rules:**
- Slashes (`/`) separate folder levels
- The last segment becomes the file name (the extension is added automatically)
- Each segment is sanitized for filesystem compatibility
- If `{track}` is empty (no track number), leftover ` - ` separators are cleaned up automatically

**Examples:**

```env
# Default (same as before this feature existed)
FOLDER_TEMPLATE={artist}/{album}/{track} - {title}
# → Radiohead/OK Computer/06 - Karma Police.mp3

# With year and quality in album folder
FOLDER_TEMPLATE={artist}/[{year}] {album} ({quality})/{track} - {title}
# → Radiohead/[1997] OK Computer (MP3_128)/06 - Karma Police.mp3

# Genre-based with disc number
FOLDER_TEMPLATE={genre}/{artist} - {year} - {album}/{disc}-{track} - {title}
# → Alternative/Radiohead - 1997 - OK Computer/1-06 - Karma Police.mp3
```

### Library

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `Library:DownloadPath` | `DOWNLOAD_PATH` | Directory where downloaded songs are stored | *required* |

### External Playlists

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `Subsonic:EnableExternalPlaylists` | `ENABLE_EXTERNAL_PLAYLISTS` | Enable/disable external playlist support | `true` |
| `Subsonic:PlaylistsDirectory` | `PLAYLISTS_DIRECTORY` | Directory name where M3U playlist files are created | `playlists` |

**How external playlists work:**

1. Search for playlists from Deezer, Qobuz, or Yandex using the global search in your Subsonic client
2. When you "star" (favorite) a playlist, octo-fiesta automatically downloads all tracks
3. An M3U playlist file is created in `{DownloadPath}/playlists/` with relative paths to downloaded tracks
4. Individual tracks are added to the M3U as they are played or downloaded

See [Playlists](Playlists) for more details and known limitations.

> **Note**: Due to client-side filtering, playlists from streaming providers may not appear in the "Playlists" tab of some clients, but will show up in global search results. SquidWTF with Qobuz backend does not support playlists due to API limitations (Tidal backend supports playlists).

---

## Deezer Settings

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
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

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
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

SquidWTF is a third-party service that provides access to Qobuz, Tidal, and Amazon Music catalogs without requiring personal credentials. Perfect for trying out octo-fiesta without setting up provider accounts.

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `SquidWTF:Source` | `SQUIDWTF_SOURCE` | Backend to use: `Qobuz`, `Tidal`, or `AmazonMusic` | `Qobuz` |
| `SquidWTF:Quality` | `SQUIDWTF_QUALITY` | Preferred audio quality | *auto (highest available)* |
| `SquidWTF:Country` | *(no `.env` alias)* | Regional catalog for the Amazon Music backend: `US`, `DE`, or `AU`. Set via `SquidWTF__Country` or `appsettings.json` (Amazon Music only) | `US` |
| `SquidWTF:InstanceTimeoutSeconds` | `SQUIDWTF_INSTANCE_TIMEOUT` | Timeout in seconds before switching to next instance (Tidal only) | `5` |
| `SquidWTF:Instances` | `SQUIDWTF_INSTANCE` | Force a specific Tidal API instance URL (e.g. a self-hosted hifi-api). Disables the remote instances list | *unset* |
| `SquidWTF:InstancesUrl` | `SQUIDWTF_INSTANCES_URL` | Override URL of the remote `instances.json` registry (ignored if a custom instance is set) | `https://tidal-uptime.geeked.wtf/` |
| `SquidWTF:QobuzBaseUrl` | `SQUIDWTF_QOBUZ_BASE_URL` | Override base URL of the Qobuz backend (e.g. a self-hosted qobuz-dl instance). Useful when the public instance is rate-limited or CAPTCHA-walled (Qobuz only) | `https://qobuz.squid.wtf` |

### Amazon Music backend

Set `SQUIDWTF_SOURCE=AmazonMusic` to stream through `amz.squid.wtf`. No credentials are needed. The service is protected by a proof-of-work captcha that octo-fiesta solves automatically.

The catalog is regional. Choose it with `SquidWTF:Country` (`US`, `DE`, or `AU`). This setting has no `.env` alias in the default `docker-compose.yml`, so set it through a direct environment variable or `appsettings.json`.

```yaml
# docker-compose.yml override
environment:
  - SquidWTF__Source=AmazonMusic
  - SquidWTF__Country=DE
```

```json
"SquidWTF": {
  "Source": "AmazonMusic",
  "Country": "DE"
}
```

Amazon delivers CENC-encrypted CMAF streams. octo-fiesta decrypts them in pure .NET, so no external binary such as ffmpeg is required. Downloads keep the MP4 container and are saved as `.m4a` regardless of the inner codec.

### Instance Failover (Tidal only)

When using the Tidal backend, octo-fiesta automatically loads a list of available API instances from a remote source. If the current instance doesn't respond within the configured timeout, it automatically switches to the next available instance. This ensures high availability even when some instances are slow or unavailable.

- The working instance is remembered for the lifetime of the application
- If an instance becomes slow again, it will automatically switch to another one
- Instance list is fetched at startup from the community-maintained registry

#### Using a self-hosted or custom hifi-api instance

If you run your own hifi-api instance (or want to pin a specific one), set `SQUIDWTF_INSTANCE` to its URL. This disables the remote registry lookup entirely — only the URL(s) you provide are used.

```env
# .env — single self-hosted instance
SQUIDWTF_SOURCE=Tidal
SQUIDWTF_INSTANCE=https://hifi-api.mydomain.com
```

For **multiple custom instances** (primary + backups for failover), use the direct ASP.NET Core format instead of `.env` aliases:

```yaml
# docker-compose.yml override
environment:
  - SquidWTF__Instances__0=https://hifi-api.mydomain.com
  - SquidWTF__Instances__1=https://hifi-api.backup.com
```

Or in `appsettings.json`:

```json
"SquidWTF": {
  "Source": "Tidal",
  "Instances": [
    "https://hifi-api.mydomain.com",
    "https://hifi-api.backup.com"
  ]
}
```

If you want to keep using a community registry but the default one is down, override just the registry URL with `SQUIDWTF_INSTANCES_URL`.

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

**For Amazon Music backend:**

| Value | Description |
|-------|-------------|
| `FLAC_24` | Ultra HD FLAC 24-bit (aliases: `ULTRAHD`, `BEST`) |
| `FLAC_16` | HD FLAC 16-bit (alias: `HD`) |
| `AAC` | AAC 256 kbps (aliases: `AAC_256`, `HIGH`) |
| `OPUS` | Opus |
| `ATMOS` | Dolby Atmos |

---

## Yandex Music Settings

Yandex Music requires an OAuth token. See [Getting Yandex Credentials (OAuth Token)](Getting-Yandex-Credentials-(OAuth-Token)) for how to obtain it.

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `Yandex:OAuthToken` | `YANDEX_OAUTH_TOKEN` | OAuth token for API access (required) | *required* |
| `Yandex:Quality` | `YANDEX_QUALITY` | Preferred audio quality | `FLAC` |
| `Yandex:Language` | `YANDEX_LANGUAGE` | Language for API responses. Some titles and curated playlists are translated. Available: `en`, `uz`, `uk`, `us`, `ru`, `kk`, `hy` | `ru` |
| `Yandex:IncludeUnavailable` | `YANDEX_INCLUDE_UNAVAILABLE_TRACKS` | Include tracks marked unavailable in search results, albums, and playlists | `false` |

### Yandex Quality Options

| Value | Description |
|-------|-------------|
| `FLAC` | FLAC 16-bit/44.1kHz (default) |
| `MP3_320` | MP3 320 kbps |
| `AAC_256` | AAC 256 kbps |
| `AAC_192` | AAC 192 kbps |
| `MP3_192` | MP3 192 kbps |
| `AAC_64` | AAC 64 kbps |

If not specified or unavailable, the highest available quality is used.

---

## Configuration Examples

### Docker with SquidWTF (easiest)

`.env` file:

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=SquidWTF
SQUIDWTF_SOURCE=Qobuz
SQUIDWTF_QUALITY=27
```

### Docker with Qobuz

`.env` file:

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=Qobuz
QOBUZ_USER_AUTH_TOKEN=your_token_here
QOBUZ_USER_ID=your_user_id_here
QOBUZ_QUALITY=FLAC_24_HIGH
```

### Docker with Deezer

`.env` file:

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=Deezer
DEEZER_ARL=your_arl_token_here
DEEZER_ARL_FALLBACK=optional_backup_token
DEEZER_QUALITY=FLAC
```

### Docker with SquidWTF (Amazon Music backend)

The country has no `.env` alias, so set it as a direct environment variable.

`.env` file:

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=SquidWTF
SQUIDWTF_SOURCE=AmazonMusic
SQUIDWTF_QUALITY=FLAC_24
```

`docker-compose.yml` override for the country:

```yaml
environment:
  - SquidWTF__Country=US
```

### Docker with Yandex Music

`.env` file:

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=Yandex
YANDEX_OAUTH_TOKEN=your_token_here
YANDEX_QUALITY=FLAC
```

### appsettings.json (full example)

```json
{
  "Subsonic": {
    "Url": "http://your-navidrome-server:4533",
    "MusicService": "Qobuz",
    "AutoUpgradeQuality": false,
    "FolderTemplate": "{artist}/{album}/{track} - {title}",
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
    "Country": "US",
    "InstanceTimeoutSeconds": 5,
    "Instances": null,
    "InstancesUrl": null
  },
  "Yandex": {
    "OAuthToken": "your-yandex-oauth-token",
    "Quality": "FLAC",
    "Language": "ru",
    "IncludeUnavailable": false
  }
}
```

---

## Environment Variable Naming

The variable names used on this page (`MUSIC_SERVICE`, `SUBSONIC_URL`, `DEEZER_ARL`, etc.) are **`.env` file variable names**. They are translated to the ASP.NET Core format by the provided `docker-compose.yml`.

If you define environment variables **directly** (e.g. in a custom Docker Compose `environment:` block, via `export`, or in a systemd unit), you must use the `Section__Key` format:

| `.env` name (via docker-compose) | Direct env var (`Section__Key` format) | appsettings.json path |
|----------------------------------|----------------------------------------|-----------------------|
| `SUBSONIC_URL` | `Subsonic__Url` | `Subsonic:Url` |
| `MUSIC_SERVICE` | `Subsonic__MusicService` | `Subsonic:MusicService` |
| `DOWNLOAD_PATH` | `Library__DownloadPath` | `Library:DownloadPath` |
| `DEEZER_ARL` | `Deezer__Arl` | `Deezer:Arl` |
| `SQUIDWTF_SOURCE` | `SquidWTF__Source` | `SquidWTF:Source` |
| `SQUIDWTF_INSTANCE` | `SquidWTF__Instances__0` | `SquidWTF:Instances[0]` |
| `SQUIDWTF_INSTANCES_URL` | `SquidWTF__InstancesUrl` | `SquidWTF:InstancesUrl` |
| *(no alias)* | `SquidWTF__Country` | `SquidWTF:Country` |
| `YANDEX_OAUTH_TOKEN` | `Yandex__OAuthToken` | `Yandex:OAuthToken` |
| `YANDEX_LANGUAGE` | `Yandex__Language` | `Yandex:Language` |
| `FOLDER_TEMPLATE` | `Subsonic__FolderTemplate` | `Subsonic:FolderTemplate` |
| `DISABLE_LIBRARY_SCAN` | `Subsonic__DisableLibraryScan` | `Subsonic:DisableLibraryScan` |

The full mapping is defined in `docker-compose.yml`.
