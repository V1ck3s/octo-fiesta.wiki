This guide explains how to connect octo-fiesta to Apple Music. octo-fiesta does not sign in to Apple itself. A self-hosted [alacarte](https://github.com/norifm/alacarte) instance holds the Apple Music account and decrypts the songs, and octo-fiesta reaches it with the token of alacarte's octo-fiesta integration.

## Prerequisites

- An Apple ID with an active Apple Music subscription
- Docker and Docker Compose on a `linux/amd64` host, as alacarte's FairPlay wrapper only runs there
- A folder for alacarte's downloads that your Subsonic server does not scan

## Step 1 - Run alacarte

Follow alacarte's [Quick start](https://github.com/norifm/alacarte#quick-start). Clone it, copy `.env.example` to `.env`, set `MUSIC_PATH` to the folder for its downloads and run `docker compose up -d --build`. Then open `http://<your-host>:7373` and create alacarte's own login with the setup token shown in `docker compose logs web`.

`MUSIC_PATH` must not be your Subsonic library. octo-fiesta moves each song out of it into its own library, so a scanned folder would show every song twice for a moment.

## Step 2 - Sign in to your Apple ID in alacarte

1. In alacarte, open **Settings** and enter your Apple ID email and password
2. Enter the 6-digit code when Apple asks for one. If your trusted device only shows Allow / Not Me, get a code from Settings → Apple ID → Sign-In & Security → Get Verification Code on that device
3. Wait until alacarte shows **Ready**

The session is kept in alacarte's data folder, so this is done once. Apple ID accounts protected by hardware security keys cannot sign in this way, see alacarte's [wrapper notes](https://github.com/norifm/alacarte/tree/main/wrapper#security-keys).

## Step 3 - Turn on the octo-fiesta integration

1. In alacarte, open **Settings → Integrations**
2. Turn on the octo-fiesta integration
3. Copy the token it shows. This is your `APPLE_MUSIC_API_TOKEN`

The token only opens alacarte's integration API, and the integration stays off until you turn it on.

## Step 4 - Configure octo-fiesta

octo-fiesta needs alacarte's address, the token, and alacarte's music folder mounted inside its container.

### Using Docker (`.env` file):

```env
MUSIC_SERVICE=AppleMusic
APPLE_MUSIC_ALACARTE_URL=http://alacarte-web:7373
APPLE_MUSIC_API_TOKEN=your_token_here
APPLE_MUSIC_ALACARTE_MUSIC_PATH=/alacarte-music
```

And in `docker-compose.yml`, the same host folder as alacarte's `MUSIC_PATH` among octo-fiesta's volumes:

```yaml
    volumes:
      - ./alacarte/music:/alacarte-music
```

`http://alacarte-web:7373` works when both containers share a Docker network. Otherwise use the host's address.

### Using `appsettings.json`:

```json
{
  "Subsonic": {
    "MusicService": "AppleMusic"
  },
  "AppleMusic": {
    "AlacarteUrl": "http://alacarte-web:7373",
    "ApiToken": "your_token_here",
    "AlacarteMusicPath": "/alacarte-music"
  }
}
```

## Step 5 - Verify configuration

When you start octo-fiesta, the Apple Music section of the startup validation shows the alacarte address, the masked token and the music folder, then `alacarte: REACHABLE`.

## Quality

The format is chosen in alacarte's own settings, FLAC by default, or ALAC, AAC or Dolby Atmos. octo-fiesta keeps whatever alacarte delivers and does not try to upgrade it.

## Troubleshooting

### "API token: INVALID"
- The token was changed in alacarte, or was copied incompletely. Copy it again from Settings → Integrations.

### "alacarte: INTEGRATION OFF"
- The octo-fiesta integration is turned off in alacarte's Settings → Integrations.

### "alacarte music folder: NOT FOUND"
- `APPLE_MUSIC_ALACARTE_MUSIC_PATH` must be the path inside octo-fiesta's container where alacarte's music folder is mounted.

### Downloads stay in alacarte's folder
- octo-fiesta could not delete them after copying. When alacarte runs with `PUID` and `PGID`, give octo-fiesta the same user.

### Apple sign-in fails
- See alacarte's [sign-in troubleshooting](https://github.com/norifm/alacarte#sign-in-troubleshooting). Avoid retrying many times in a row, as Apple can lock the account.

---

**Note:** alacarte runs its downloads one at a time, and Apple throttles large batches. See [Supported Music Providers](Supported-Music-Providers#apple-music) for how the provider works.
