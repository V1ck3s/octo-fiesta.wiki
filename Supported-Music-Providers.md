# Supported Music Providers

octo-fiesta supports multiple music streaming providers. This page details each provider's features, quality options, and requirements.

---

## Provider Comparison

| Provider | Credentials Required | Max Quality | Hi-Res Support | Playlist Support |
|----------|---------------------|-------------|----------------|------------------|
| [Deezer](#deezer) (default) | Yes | FLAC 16-bit | No | Yes |
| [Qobuz](#qobuz) | Yes | FLAC 24-bit/192kHz | Yes | Yes |
| [Tidal](#tidal) | Yes | FLAC 24-bit/192kHz | Yes | Yes |
| [Yandex Music](#yandex-music) | Yes | FLAC 16-bit | No | Yes |
| [SquidWTF](#squidwtf) (deprecated) | No | FLAC 24-bit | Yes | Tidal backend only |

---

## SquidWTF

> **⚠️ Deprecated.** The upstream squid.wtf music services are down. `qobuz.squid.wtf` no longer resolves, and the public Tidal instances only serve search results and 30-second previews. The Amazon Music and Deemix backends have been removed from octo-fiesta. The provider is kept for users running a self-hosted Tidal instance and may be removed in a future release. Use [Deezer](#deezer) (the current default) or the native [Tidal](#tidal) provider instead, which streams from your own account.

[SquidWTF](https://squid.wtf/) is a third-party service that provided access to Qobuz and Tidal catalogs without requiring personal credentials.

### Limitations

- **Upstream services down** - See the deprecation notice above
- **Third-party dependency** - Relies on an external service
- **Playlists on Tidal only** - SquidWTF supports playlist search only with the Tidal backend
- **No personal library** - Cannot access your personal Qobuz/Tidal favorites

### Configuration

```env
MUSIC_SERVICE=SquidWTF
SQUIDWTF_SOURCE=Qobuz  # or Tidal
SQUIDWTF_QUALITY=27    # See quality options below
```

### Quality Options

**Qobuz backend:**

| Value | Format | Description |
|-------|--------|-------------|
| `27` | FLAC | 24-bit Hi-Res (up to 192kHz) |
| `7` | FLAC | 16-bit CD quality (44.1kHz) |
| `6` | MP3 | 320 kbps |
| `5` | MP3 | 128 kbps |

**Tidal backend:**

| Value | Format | Description |
|-------|--------|-------------|
| `HI_RES_LOSSLESS` | FLAC | Hi-Res lossless |
| `LOSSLESS` | FLAC | CD quality lossless |
| `HIGH` | AAC | 320 kbps |
| `LOW` | AAC | 96 kbps |

---

## Qobuz

[Qobuz](https://www.qobuz.com/) is a premium music streaming service known for its Hi-Res audio offerings.

### Advantages

- **True Hi-Res audio** - Up to 24-bit/192kHz FLAC
- **Extensive catalog** - Large library of Hi-Res content
- **Playlist support** - Search and download Qobuz playlists
- **Editorial content** - Access to Qobuz-curated playlists

### Limitations

- **Subscription required** - Hi-Res requires Sublime/Studio subscription
- **Token expiration** - Credentials may need periodic refresh
- **Regional availability** - Not available in all countries

### Configuration

```env
MUSIC_SERVICE=Qobuz
QOBUZ_USER_AUTH_TOKEN=your_token_here
QOBUZ_USER_ID=your_user_id_here
QOBUZ_QUALITY=FLAC_24_HIGH
```

### Quality Options

| Value | Format | Bit Depth | Sample Rate | Requirements |
|-------|--------|-----------|-------------|--------------|
| `FLAC_24_HIGH` | FLAC | 24-bit | up to 192kHz | Sublime/Studio |
| `FLAC_24_LOW` | FLAC | 24-bit | up to 96kHz | Sublime/Studio |
| `FLAC` | FLAC | 16-bit | 44.1kHz | Premium+ |
| `FLAC_16` | FLAC | 16-bit | 44.1kHz | Premium+ |
| `MP3_320` | MP3 | - | - | Any |

### Getting Credentials

See [Getting Qobuz Credentials (User ID & Token)](Getting-Qobuz-Credentials-(User-ID-&-Token)) for detailed instructions.

---

## Deezer

[Deezer](https://www.deezer.com/) is a popular music streaming service with a large catalog and good regional availability.

### Advantages

- **Wide availability** - Available in most countries
- **Large catalog** - Extensive music library
- **Playlist support** - Search and download Deezer playlists
- **Fallback token** - Supports backup ARL for reliability

### Limitations

- **No Hi-Res** - Maximum quality is CD-quality FLAC (16-bit/44.1kHz)
- **Premium required** - FLAC and MP3 320 require paid subscription
- **ARL expiration** - Token may expire and need refresh

### Configuration

```env
MUSIC_SERVICE=Deezer
DEEZER_ARL=your_arl_token_here
DEEZER_ARL_FALLBACK=optional_backup_token
DEEZER_QUALITY=FLAC
```

### Quality Options

| Value | Format | Bitrate | Requirements |
|-------|--------|---------|--------------|
| `FLAC` | FLAC | ~1000 kbps | Premium/HiFi |
| `MP3_320` | MP3 | 320 kbps | Premium |
| `MP3_128` | MP3 | 128 kbps | Free |

### Getting Credentials

See [Getting Deezer Credentials (ARL Token)](Getting-Deezer-Credentials-(ARL-Token)) for detailed instructions.

### Fallback Token

Deezer supports a fallback ARL token. If your primary token fails or expires, octo-fiesta will automatically try the fallback:

```env
DEEZER_ARL=primary_token
DEEZER_ARL_FALLBACK=backup_token
```

This is useful for:
- Ensuring uninterrupted service during token refresh
- Using multiple Deezer accounts

---

## Tidal

[Tidal](https://tidal.com/) is a streaming service with a large Hi-Res catalog. This provider talks to Tidal's own API with your account, so what you can download is decided by your subscription rather than by a third party.

### Advantages

- **Hi-Res audio** - FLAC 24-bit up to 192kHz with a HiFi Plus plan
- **Playlist support** - Search and download Tidal playlists
- **Automatic quality fallback** - Asks for the best tier and steps down until your plan is allowed to stream the track
- **Rich metadata** - ISRC, copyright, multi-artist credits and high-resolution cover art

### Limitations

- **Subscription required** - A free or expired account can search but gets nothing to stream
- **Quality follows the plan** - The quality setting is a ceiling; Tidal serves the best tier the subscription allows, so a mid plan gets AAC even when Hi-Res is requested
- **HiFi Plus needed for Hi-Res** - Standard HiFi tops out at 16-bit FLAC
- **Persistent token store required** - The refresh token has to survive restarts, see below
- **Regional catalog** - Availability follows the country of your account and cannot be overridden

### Configuration

```env
MUSIC_SERVICE=Tidal
TIDAL_TOKEN_STORE=/config/tidal-tokens.json
TIDAL_QUALITY=LOSSLESS
```

Tidal uses an OAuth login rather than a copy-paste token. Run the login helper once, log in through the address it prints, paste the redirect back, and the tokens are written to the token store. The helper explains where to find that redirect, which Tidal does not leave in the address bar.

```bash
docker compose run --rm octo-fiesta --tidal-login
```

Keep the token store on a mounted volume. Access tokens are short-lived and renewed automatically, but a token store that is lost or read-only means logging in again.

### Quality Options

| Value | Format | Description |
|-------|--------|-------------|
| `HI_RES_LOSSLESS` | FLAC | Hi-Res lossless, 24-bit up to 192kHz (HiFi Plus) |
| `LOSSLESS` | FLAC | CD quality lossless, 16-bit/44.1kHz (HiFi) |
| `HIGH` | AAC | 320 kbps |
| `LOW` | AAC | 96 kbps |

Hi-Res tracks are delivered as FLAC inside a fragmented MP4 container and saved as `.m4a`. The audio is lossless, only the container differs.

### Getting Credentials

See [Getting Tidal Credentials (OAuth Tokens)](Getting-Tidal-Credentials-(OAuth-Tokens)) for detailed instructions.

---

## Yandex Music

[Yandex Music](https://music.yandex.com/) is a streaming service with a large catalog, strong in Russian and Eastern European music.

### Advantages

- **Large catalog** - Extensive library, especially for Russian and Eastern European music
- **Lossless audio** - CD-quality FLAC (16-bit/44.1kHz)
- **Playlist support** - Search and download Yandex playlists
- **Localized metadata** - Track, album, and playlist titles can be returned in a chosen language

### Limitations

- **Credentials required** - Needs a Yandex OAuth token
- **No Hi-Res** - Maximum quality is CD-quality FLAC (16-bit/44.1kHz)
- **Regional availability** - Some content is region-restricted

### Configuration

```env
MUSIC_SERVICE=Yandex
YANDEX_OAUTH_TOKEN=your_token_here
YANDEX_QUALITY=FLAC
```

### Quality Options

| Value | Format | Description |
|-------|--------|-------------|
| `FLAC` | FLAC | CD quality, 16-bit/44.1kHz (default) |
| `MP3_320` | MP3 | 320 kbps |
| `AAC_256` | AAC | 256 kbps |
| `AAC_192` | AAC | 192 kbps |
| `MP3_192` | MP3 | 192 kbps |
| `AAC_64` | AAC | 64 kbps |

### Getting Credentials

See [Getting Yandex Credentials (OAuth Token)](Getting-Yandex-Credentials-(OAuth-Token)) for detailed instructions.

---

## Choosing a Provider

### For beginners / Testing

**Recommended: Deezer**
- Free account is enough to get an ARL token
- Large catalog, FLAC 16-bit with a paid plan
- The default provider

### For best quality

**Recommended: Qobuz or Tidal**
- True Hi-Res audio (24-bit/192kHz)
- Best for audiophiles
- Requires subscription, HiFi Plus for Hi-Res on Tidal

### For best catalog / availability

**Recommended: Deezer**
- Available in most countries
- Large music catalog
- Good for mainstream music

---

## Troubleshooting

### "Invalid credentials" errors

1. Re-authenticate with your provider's website
2. Extract fresh credentials following the guides above
3. Update your configuration
4. Restart octo-fiesta

### "Track unavailable" errors

- Some tracks may be region-restricted
- Some tracks may not be available on your provider
- Try searching for an alternative version

### Quality lower than expected

- Verify your subscription tier supports the requested quality
- Some tracks may not be available in Hi-Res
- Check the startup logs for quality information

---

## Future Providers

Additional providers may be added in future releases. If you'd like to see a specific provider supported, please open an issue on [GitHub](https://github.com/V1ck3s/octo-fiesta/issues).
