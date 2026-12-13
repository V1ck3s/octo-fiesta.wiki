# Supported Music Providers

octo-fiesta supports multiple music streaming providers. This page details each provider's features, quality options, and requirements.

---

## Provider Comparison

| Provider | Credentials Required | Max Quality | Hi-Res Support | Playlist Support |
|----------|---------------------|-------------|----------------|------------------|
| [Deezer](#deezer) | Yes | FLAC 16-bit | No | Yes |
| [Qobuz](#qobuz) | Yes | FLAC 24-bit/192kHz | Yes | Yes |
| [Tidal](#tidal) | Yes | FLAC 24-bit/192kHz | Yes | Yes |
| [Yandex Music](#yandex-music) | Yes | FLAC 16-bit | No | Yes |
| [Apple Music](#apple-music) | Yes | ALAC 24-bit/192kHz | Yes | Yes |
| [YouTube Music](#youtube-music) (default) | No | AAC 128 kbps | No | Yes |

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

[Tidal](https://tidal.com/) is a streaming service with a large Hi-Res catalog. This provider talks to Tidal's own API with your account, so what you can download is decided by your subscription rather than by a third party. It can also go through a self-hosted [hifi-api](https://github.com/binimum/hifi-api) instance that holds the accounts, see below.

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

### Through a self-hosted hifi-api instance

If you run a [hifi-api](https://github.com/binimum/hifi-api) instance, set its address instead of logging in. The instance holds the Tidal accounts, so octo-fiesta needs no token store, and the quality setting works the same.

```env
MUSIC_SERVICE=Tidal
TIDAL_HIFI_API_URL=http://hifi-api:8000
```

This replaces the former SquidWTF provider. See [Configuration](Configuration#self-hosted-hifi-api-instance) for the details.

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

## Apple Music

[Apple Music](https://music.apple.com/) has one of the largest catalogs, with ALAC up to 24-bit/192kHz. Its songs are protected by FairPlay, so octo-fiesta reaches it through a self-hosted [alacarte](https://github.com/norifm/alacarte) instance, which holds the Apple Music account and decrypts the files with its FairPlay wrapper.

### Advantages

- **Large catalog** - The whole Apple Music catalog, curated playlists included
- **Hi-Res lossless** - ALAC up to 24-bit/192kHz, saved as FLAC by default
- **Playlist support** - Search Apple Music playlists, or paste a music.apple.com playlist link

### Limitations

- **Needs alacarte** - alacarte runs next to octo-fiesta, with its wrapper container signed in to an Apple ID that has a paid subscription. The wrapper is `linux/amd64` only
- **Shared folder** - octo-fiesta must see alacarte's music folder
- **Format set in alacarte** - FLAC, ALAC, AAC or Dolby Atmos is chosen in alacarte's settings, so octo-fiesta does not upgrade the quality of these files
- **One download at a time** - alacarte runs its downloads one after the other, and Apple throttles large batches

### How it works

alacarte answers the searches and the catalog pages. When a song is played, octo-fiesta asks alacarte to download it. alacarte saves it in its own music folder, and octo-fiesta moves the file from there into its own library, with its folder layout and tags, like any other provider. The file is then gone from alacarte's folder, so that folder must not be one your Subsonic server scans, or the song would show twice for a moment.

### Configuration

```env
MUSIC_SERVICE=AppleMusic
APPLE_MUSIC_ALACARTE_URL=http://alacarte-web:7373
APPLE_MUSIC_API_TOKEN=token_from_alacarte
APPLE_MUSIC_ALACARTE_MUSIC_PATH=/alacarte-music
```

### Getting Credentials

alacarte signs in to the Apple ID, and its octo-fiesta integration gives the token octo-fiesta uses. See [Getting Apple Music Credentials (alacarte Token)](Getting-Apple-Music-Credentials-(alacarte-Token)) for detailed instructions.

---

## YouTube Music

[YouTube Music](https://music.youtube.com/) reads its catalog and downloads its songs without an account. The songs are downloaded with [YoutubeExplode](https://github.com/Tyrrrz/YoutubeExplode), and neither ffmpeg nor yt-dlp is needed.

### Advantages

- **No account** - Nothing to configure besides `MUSIC_SERVICE`
- **Large catalog** - Albums from labels, and songs found only on YouTube
- **Playlist support** - Search YouTube Music playlists, or paste a music.youtube.com or youtube.com playlist link
- **Radios and similar artists** - The radio YouTube Music plays after a song or an artist, and the artists their fans also like

### Limitations

- **AAC 128 kbps** - YouTube serves this quality without an account. The 256 kbps of YouTube Music Premium needs a signed-in session, which the app octo-fiesta presents itself as cannot use
- **YouTube changes** - YouTube changes what it asks of the apps it serves now and then. Downloads then stop until octo-fiesta updates YoutubeExplode. The startup validation checks that the catalog answers and that a song can be streamed
- **Fewer tags** - YouTube Music gives no ISRC, genre or disc number. With `MUSICBRAINZ_LOOKUP=true`, the ISRC of the recording MusicBrainz finds by title, artist and duration is written in the file
- **Age-restricted videos** - They cannot be downloaded

### Metadata

Album pages give the title, artists, year, release type, track numbers and cover. The description of a recording delivered by a label adds the label, the copyright line, the release date and the writers when the song is downloaded. Playlists can also hold videos uploaded by YouTube users, which are tagged with the channel as artist and no album.

Without an account, YouTube Music lists the official music video of an album track when there is one. octo-fiesta downloads the recording itself instead, which the track's credits link to.

### Configuration

```env
MUSIC_SERVICE=YouTubeMusic
```

---

## Radios and Similar Artists

Instant mixes and radios get the provider's own radio, and artist pages get its similar artists. Each provider offers these through a different part of its catalogue.

| Provider | Radio from a song | Radio from an artist | Similar artists |
|----------|-------------------|----------------------|-----------------|
| Deezer | Track mix of the Deezer app | Artist radio | Yes |
| Qobuz | Track radio | Artist radio | Yes |
| Tidal | Track radio, or Tidal's recommendations when the track has none | Artist radio | Yes |
| Yandex Music | Similar tracks | No | Yes |
| Apple Music | No | No | No |
| YouTube Music | Radio of the song | Radio of the artist | Yes |

alacarte does not give Apple Music's radios or similar artists, so Apple Music only gets those Navidrome finds in the library.

---

## Choosing a Provider

### For beginners / Testing

**Recommended: YouTube Music**
- No account and nothing to configure
- Large catalog, AAC 128 kbps
- The default provider

**Or Deezer**, whose free account is enough to get an ARL token, with FLAC 16-bit on a paid plan.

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
