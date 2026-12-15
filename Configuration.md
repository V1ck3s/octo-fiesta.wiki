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
| `Subsonic:Url` | `SUBSONIC_URL` | URL of your Navidrome/Subsonic server. With Docker, `localhost` is the octo-fiesta container itself, so use the Navidrome container name or the host's IP address | *required* |
| `Subsonic:MusicService` | `MUSIC_SERVICE` | Music provider to use: `Deezer`, `Qobuz`, `Tidal`, `Yandex`, `AppleMusic` or `YouTubeMusic`. Deezer was the default before YouTube Music, so an installation that relied on it needs `MUSIC_SERVICE=Deezer` to keep it | `YouTubeMusic` |
| `Subsonic:AutoUpgradeQuality` | `AUTO_UPGRADE_QUALITY` | Re-download existing MP3 tracks as FLAC when higher quality is available. In `Album` download mode, playing one track also upgrades the rest of its album. The new file takes the folder and name of the old one, only its extension may change, and keeps its tags, so a library sorted or retagged with Picard or beets stays as it is. The old file is kept if the provider has nothing better or if the new one differs in length by more than 5 seconds | `false` |
| `Subsonic:StarMode` | `STAR_MODE` | What starring a song or album from a streaming provider does. `Download` downloads it to the library. `DownloadAndFavorite` also adds it to the Subsonic server's favorites once the library scan has picked it up. Items already in the library are always added to the favorites | `Download` |
| `Subsonic:FolderTemplate` | `FOLDER_TEMPLATE` | Template for organizing downloaded files into folders | `{artist}/{album}/{track} - {title}` |
| `Subsonic:DisableLibraryScan` | `DISABLE_LIBRARY_SCAN` | Skip triggering a Subsonic library scan after a download completes | `false` |
| `Subsonic:ReuseLibraryTracks` | `REUSE_LIBRARY_TRACKS` | Play a recording the library already holds on another album, such as a hit that is also on a compilation, instead of downloading it again. Set to `false` to download every album in full, at the cost of duplicate files | `true` |
| `Subsonic:MetadataCacheMinutes` | `METADATA_CACHE_MINUTES` | Minutes the provider's searches, songs, albums, artists and playlists are kept in memory. Pages opened again load at once and the provider is asked far less often. Memory use stays under about 50 MB. `0` asks the provider every time | `10` |
| `Subsonic:MusicBrainzLookup` | `MUSICBRAINZ_LOOKUP` | Look up each downloaded track on MusicBrainz, the recording by its ISRC and the release by its barcode, and write both ids in the tags. Scrobblers such as multi-scrobbler use them to find the cover on the Cover Art Archive. MusicBrainz allows one request per second, so each track takes about a second longer to be written. A track MusicBrainz does not know is written without them. A track its provider gives no ISRC for, such as on YouTube Music, gets the one of the recording found by its title, artist and duration | `false` |
| `Subsonic:SimilarSongsMode` | `SIMILAR_SONGS_MODE` | Where the songs of the instant mixes and radios clients start from a song or an artist come from. `Mixed` alternates the library's songs and the provider's radio. `Provider` gives the provider's radio alone, in its own order, and the library's songs only when it has none. `Library` gives the library's songs alone. Every song played from the provider's radio is downloaded, so a long radio fills the library, faster with `Provider`. See [getSimilarSongs](API-Endpoints#get-restgetsimilarsongs-and-get-restgetsimilarsongs2) | `Mixed` |
| `Subsonic:ExternalSimilarArtists` | `EXTERNAL_SIMILAR_ARTISTS` | Add the artists the provider finds similar to the similar artists of an artist page. Nothing is downloaded until a song is played | `true` |
| `Subsonic:ExternalAdminsOnly` | `EXTERNAL_ADMINS_ONLY` | Only Subsonic admins see and download music from the streaming provider. Other users get their library as if octo-fiesta were not there, with no search results, downloads or quality upgrades from the provider | `false` |
| `Subsonic:TrustedProxies` | `TRUSTED_PROXIES` | Reverse proxies allowed to give the client address, as IP addresses or CIDR ranges separated by commas. See [Client address](#client-address) | *none* |
| `Subsonic:StreamWhileDownloading` | `STREAM_WHILE_DOWNLOADING` | Start playing a track that is not downloaded yet while it downloads, instead of once the whole file is downloaded and tagged. See [Stream while downloading](#stream-while-downloading) | `false` |
| `Subsonic:BackgroundDownloadPause` | `BACKGROUND_DOWNLOAD_PAUSE` | Seconds to wait between two background downloads, such as the rest of an album, a quality upgrade, a starred album or a playlist. Spreading them out lowers the risk of the provider flagging the account. The track being played never waits | `0` |
| `Subsonic:BackgroundDownloadsPerHour` | `BACKGROUND_DOWNLOADS_PER_HOUR` | Most background downloads started in an hour, `0` for no limit. Once it is reached, the next ones wait. The track being played is not counted and never waits | `0` |
| `Subsonic:StreamPrebufferSeconds` | `STREAM_PREBUFFER_SECONDS` | Seconds of audio downloaded before such a track starts playing, to avoid a stuttering beginning. `0` starts as soon as the first bytes arrive. Only used with `STREAM_WHILE_DOWNLOADING=true` | `3` |

### Stream while downloading

This mode is off by default. It works with Deezer, Qobuz, Yandex, and Tidal at `LOSSLESS`, which announce the file size. Other providers keep waiting for the full download.

When it is enabled, keep in mind the following limits.
- The track being played does not wait for a `MAX_CONCURRENT_DOWNLOADS` slot, so skipping through tracks downloads them side by side.
- The file sent during the download, and for a while after it so seeking stays consistent, has no tags. The client gets them from the Subsonic API.
- A seek past what is downloaded waits for that part to arrive.

### Client address

octo-fiesta tells the Subsonic server which client each request comes from, in the `X-Forwarded-For` and `X-Real-IP` headers. Navidrome then logs the client's address instead of octo-fiesta's, so tools like fail2ban or CrowdSec can ban whoever fails to log in.

When a reverse proxy sits in front of octo-fiesta, list it in `TRUSTED_PROXIES`, for example `172.18.0.0/16` for a Docker network. octo-fiesta then reads the client address from the `X-Forwarded-For` header that proxy adds. Requests from anywhere else keep the address they come from, so a client cannot pretend to be someone else.

Navidrome only believes these headers from addresses listed in `ND_EXTAUTH_TRUSTEDSOURCES`, so add octo-fiesta's address there. That setting also lets a trusted source log a user in with the `Remote-User` header. octo-fiesta never passes that header on from a client, but anything else you list there can, so keep the list short.

### Folder Template

The `FOLDER_TEMPLATE` setting controls how downloaded files are organized on disk. The template uses placeholders that are replaced with actual metadata from each track.

**Available placeholders:**

| Placeholder | Description | Example | Fallback |
|-------------|-------------|---------|----------|
| `{artistLetter}` | First character of `{artist}`, uppercased, accents folded | `R` | `Unknown` |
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
- `{artistLetter}` folds accents onto the base letter, so `Étienne Daho` lands in `E` alongside `Elton John`
- `{artistLetter}` keeps digits and symbols as they are, so `50 Cent` gets its own `5` folder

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

# Artists bucketed into one folder per letter
FOLDER_TEMPLATE={artistLetter}/{artist}/{album}/{track} - {title}
# → R/Radiohead/OK Computer/06 - Karma Police.mp3
```

### Library

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `Library:DownloadPath` | `DOWNLOAD_PATH` | Directory where downloaded songs are stored | *required* |
| `<Provider>:DownloadPath` | `<PROVIDER>_DOWNLOAD_PATH` | Directory a single provider downloads into | `Library:DownloadPath` |

#### Per-provider download path

Every provider downloads into `Library:DownloadPath`. Declaring `<Provider>:DownloadPath` sends one of them to a directory of its own while the others keep using the shared one. The accepted provider names are `Deezer`, `Qobuz`, `Tidal`, `Yandex`, `AppleMusic` and `YouTubeMusic`.

```bash
# Deezer writes to its own folder, every other provider keeps the shared path
Deezer__DownloadPath=/music/deezer
```

Under Docker the value is the path inside the container, so it needs a volume of its own. The `.env` variables are `DEEZER_DOWNLOAD_PATH`, `QOBUZ_DOWNLOAD_PATH`, `TIDAL_DOWNLOAD_PATH` and `YANDEX_DOWNLOAD_PATH`, and `docker-compose.yml` ships a commented example of the volume to add. A variable left empty counts as not set.

```yaml
    volumes:
      - ./downloads:/app/downloads
      - ./downloads-deezer:/music/deezer
```

One thing to keep in mind. Your music server has to index the extra directory, otherwise it never sees those downloads. Playlists stay in a single folder under the shared path and reference a redirected track by a relative path that walks into the other directory, which the music server resolves as long as both directories sit inside the same library.

### External Playlists

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `Subsonic:EnableExternalPlaylists` | `ENABLE_EXTERNAL_PLAYLISTS` | Enable/disable external playlist support | `true` |
| `Subsonic:PlaylistsDirectory` | `PLAYLISTS_DIRECTORY` | Directory name where M3U playlist files are created | `playlists` |

**How external playlists work:**

1. Search for playlists from Deezer, Qobuz, Tidal, Yandex, Apple Music or YouTube Music using the global search in your Subsonic client
2. When you "star" (favorite) a playlist, octo-fiesta automatically downloads all tracks
3. An M3U playlist file is created in `{DownloadPath}/playlists/` with relative paths to downloaded tracks
4. Individual tracks are added to the M3U as they are played or downloaded

See [Playlists](Playlists) for more details and known limitations.

> **Note**: Due to client-side filtering, playlists from streaming providers may not appear in the "Playlists" tab of some clients, but will show up in global search results.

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
| `Qobuz:AppId` | `QOBUZ_APP_ID` | App ID, only needed when the token was issued by another Qobuz app (desktop, mobile). Set it together with the secret | *fetched from the web player* |
| `Qobuz:AppSecret` | `QOBUZ_APP_SECRET` | App secret matching `Qobuz:AppId` | *fetched from the web player* |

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

## Tidal Settings

Tidal uses an OAuth device authorization flow, so there is no token to copy from a browser. Run `--tidal-login` once and the tokens are written to the token store. A [self-hosted hifi-api instance](#self-hosted-hifi-api-instance) needs no login at all. See [Getting Tidal Credentials (OAuth Tokens)](Getting-Tidal-Credentials-(OAuth-Tokens)) for the full procedure.

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `Tidal:TokenStore` | `TIDAL_TOKEN_STORE` | Path of the JSON file holding the OAuth tokens. Must stay writable, renewals are written back to it | `./tidal-tokens.json` |
| `Tidal:Quality` | `TIDAL_QUALITY` | Preferred audio quality | *auto (best your subscription allows)* |
| `Tidal:ClientId` | `TIDAL_CLIENT_ID` | Device client octo-fiesta authenticates as. Identifies the application, not your account | *built-in working pair* |
| `Tidal:ClientSecret` | `TIDAL_CLIENT_SECRET` | Secret matching the client id | *built-in working pair* |
| `Tidal:AccessToken` | `TIDAL_ACCESS_TOKEN` | Access token obtained elsewhere, takes precedence over the token store | *optional* |
| `Tidal:RefreshToken` | `TIDAL_REFRESH_TOKEN` | Refresh token obtained elsewhere, takes precedence over the token store | *optional* |
| `Tidal:UserId` | `TIDAL_USER_ID` | Tidal user ID, resolved from the session when empty | *optional* |
| `Tidal:CountryCode` | `TIDAL_COUNTRY_CODE` | Country code driving catalogue availability, resolved from the account when empty | *optional* |
| `Tidal:HifiApiUrl` | `TIDAL_HIFI_API_URL` | Address of a self-hosted hifi-api instance. When set, every call goes through it and the token settings are ignored | *unset* |

### Self-hosted hifi-api Instance

[hifi-api](https://github.com/binimum/hifi-api) is a small server that holds one or more Tidal accounts and serves Tidal's catalogue and streams. If you run one, octo-fiesta can go through it instead of logging in with its own account. Set its address and leave the token settings empty.

```env
MUSIC_SERVICE=Tidal
TIDAL_HIFI_API_URL=http://hifi-api:8000
```

Everything else works as with your own account, `TIDAL_QUALITY` included. The country the catalogue is read from is the one the instance is configured with.

When all the playback accounts of the instance are busy, it puts the track in a queue and answers that it will be ready later. octo-fiesta then waits for it, up to 3 minutes, and cancels the request if it takes longer.

This mode replaces the former SquidWTF provider. An old configuration with `MUSIC_SERVICE=SquidWTF` stops at startup with a message naming these two settings. Tracks downloaded through SquidWTF's Tidal source stay linked to their files.

### Tidal Client

Tidal requires applications to identify themselves with a client id. This is not a per-user
credential, it is the same for every install and logging in does not change it, so octo-fiesta
ships with one that works.

The client also decides what the account may stream. Most clients are not entitled to the
`LOSSLESS` tier and answer a `LOSSLESS` request with `HIGH` in AAC, with no error at all. The
built-in one is entitled to every tier, which is why it is the default.

Tidal retires clients from time to time. A retired one is easy to recognise because it
still signs in and searches normally while refusing playback with `subStatus` 4005 and refusing
token renewal with `Client id <n> not found`. When that happens you can point octo-fiesta at a
working client yourself instead of waiting for a new release.

```env
TIDAL_CLIENT_ID=theWorkingClientId
```

A secret is only needed for a limited input device client, the kind used by TV apps, and
setting one switches the login helper to the device authorization flow.

```env
TIDAL_CLIENT_ID=theWorkingClientId
TIDAL_CLIENT_SECRET=theMatchingSecret
```

Tokens are bound to the client that issued them. After changing it the stored tokens are
ignored and you have to run `--tidal-login` again, which octo-fiesta says in the log.

### Tidal Quality Options

| Value | Description |
|-------|-------------|
| `HI_RES_LOSSLESS` | FLAC 24-bit up to 192kHz, requires HiFi Plus |
| `LOSSLESS` | FLAC 16-bit/44.1kHz, requires HiFi |
| `HIGH` | AAC 320 kbps |
| `LOW` | AAC 96 kbps |

If not specified, octo-fiesta asks for `HI_RES_LOSSLESS`. The setting is a ceiling: Tidal serves the best tier your subscription allows, and the downloaded file is labelled from what was actually delivered.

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

## Apple Music Settings

Apple Music goes through a self-hosted [alacarte](https://github.com/norifm/alacarte) instance. See [Getting Apple Music Credentials (alacarte Token)](Getting-Apple-Music-Credentials-(alacarte-Token)) for how to set it up.

| Setting | `.env` Variable | Description | Default |
|---------|-----------------|-------------|---------|
| `AppleMusic:AlacarteUrl` | `APPLE_MUSIC_ALACARTE_URL` | Address of alacarte, e.g. `http://alacarte-web:7373` | *required* |
| `AppleMusic:ApiToken` | `APPLE_MUSIC_API_TOKEN` | Token of alacarte's octo-fiesta integration, shown in its Settings → Integrations | *required* |
| `AppleMusic:AlacarteMusicPath` | `APPLE_MUSIC_ALACARTE_MUSIC_PATH` | Where alacarte's music folder is mounted in octo-fiesta. Each download moves from there into octo-fiesta's library | *required* |

The format of the files is set in alacarte's own settings.

---

## YouTube Music Settings

YouTube Music needs no account and has no settings of its own. Set `MUSIC_SERVICE=YouTubeMusic`, and songs are saved in AAC at 128 kbps. See [Supported Music Providers](Supported-Music-Providers#youtube-music) for its limits.

---

## Configuration Examples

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

### Docker with Tidal

`.env` file:

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=Tidal
TIDAL_TOKEN_STORE=/config/tidal-tokens.json
TIDAL_QUALITY=LOSSLESS
```

Then run the login once, so the token store is populated before the first start.

```bash
docker compose run --rm octo-fiesta --tidal-login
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

### Docker with Apple Music

`.env` file:

```env
SUBSONIC_URL=http://navidrome:4533
DOWNLOAD_PATH=./downloads
MUSIC_SERVICE=AppleMusic
APPLE_MUSIC_ALACARTE_URL=http://alacarte-web:7373
APPLE_MUSIC_API_TOKEN=token_from_alacarte
APPLE_MUSIC_ALACARTE_MUSIC_PATH=/alacarte-music
```

And in `docker-compose.yml`, alacarte's music folder among octo-fiesta's volumes:

```yaml
    volumes:
      - ./alacarte/music:/alacarte-music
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
  "Tidal": {
    "TokenStore": "/config/tidal-tokens.json",
    "Quality": "LOSSLESS"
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
| `DEEZER_DOWNLOAD_PATH` | `Deezer__DownloadPath` | `Deezer:DownloadPath` |
| `DEEZER_ARL` | `Deezer__Arl` | `Deezer:Arl` |
| `TIDAL_TOKEN_STORE` | `Tidal__TokenStore` | `Tidal:TokenStore` |
| `TIDAL_QUALITY` | `Tidal__Quality` | `Tidal:Quality` |
| `TIDAL_REFRESH_TOKEN` | `Tidal__RefreshToken` | `Tidal:RefreshToken` |
| `TIDAL_HIFI_API_URL` | `Tidal__HifiApiUrl` | `Tidal:HifiApiUrl` |
| `YANDEX_OAUTH_TOKEN` | `Yandex__OAuthToken` | `Yandex:OAuthToken` |
| `YANDEX_LANGUAGE` | `Yandex__Language` | `Yandex:Language` |
| `APPLE_MUSIC_ALACARTE_URL` | `AppleMusic__AlacarteUrl` | `AppleMusic:AlacarteUrl` |
| `APPLE_MUSIC_API_TOKEN` | `AppleMusic__ApiToken` | `AppleMusic:ApiToken` |
| `APPLE_MUSIC_ALACARTE_MUSIC_PATH` | `AppleMusic__AlacarteMusicPath` | `AppleMusic:AlacarteMusicPath` |
| `YOUTUBE_MUSIC_DOWNLOAD_PATH` | `YouTubeMusic__DownloadPath` | `YouTubeMusic:DownloadPath` |
| `FOLDER_TEMPLATE` | `Subsonic__FolderTemplate` | `Subsonic:FolderTemplate` |
| `DISABLE_LIBRARY_SCAN` | `Subsonic__DisableLibraryScan` | `Subsonic:DisableLibraryScan` |
| `TRUSTED_PROXIES` | `Subsonic__TrustedProxies` | `Subsonic:TrustedProxies` |
| `EXTERNAL_ADMINS_ONLY` | `Subsonic__ExternalAdminsOnly` | `Subsonic:ExternalAdminsOnly` |
| `REUSE_LIBRARY_TRACKS` | `Subsonic__ReuseLibraryTracks` | `Subsonic:ReuseLibraryTracks` |
| `METADATA_CACHE_MINUTES` | `Subsonic__MetadataCacheMinutes` | `Subsonic:MetadataCacheMinutes` |
| `MUSICBRAINZ_LOOKUP` | `Subsonic__MusicBrainzLookup` | `Subsonic:MusicBrainzLookup` |
| `SIMILAR_SONGS_MODE` | `Subsonic__SimilarSongsMode` | `Subsonic:SimilarSongsMode` |
| `EXTERNAL_SIMILAR_ARTISTS` | `Subsonic__ExternalSimilarArtists` | `Subsonic:ExternalSimilarArtists` |

The full mapping is defined in `docker-compose.yml`.
