# API Endpoints

octo-fiesta implements the [Subsonic API](http://www.subsonic.org/pages/api.jsp) and adds transparent streaming provider integration. This page documents the enhanced endpoints.

---

## Overview

octo-fiesta acts as a proxy between your Subsonic client and Navidrome server. Most API calls are passed through unchanged, but several endpoints are enhanced to merge results from streaming providers.

```
Client → octo-fiesta (proxy) → Navidrome
                ↓
         Streaming Provider
         (Deezer/Qobuz/Tidal/Yandex/Apple Music/YouTube Music)
```

---

## Enhanced Endpoints

These endpoints are modified by octo-fiesta to include streaming provider content:

### `GET /rest/search3`

**Description:** Global search across library and streaming provider.

**Enhancement:** Results from your streaming provider are merged with Navidrome results. Duplicate artists are deduplicated.

**Parameters:** Standard Subsonic `search3` parameters

**Returns:** Merged results containing:
- Local songs, albums, artists from Navidrome
- External songs, albums, artists from streaming provider
- External playlists (if enabled)

**Example:**
```
GET /rest/search3?query=metallica&artistCount=10&albumCount=10&songCount=20&u=user&p=pass&v=1.16.1&c=myapp
```

---

### `GET /rest/stream`

**Description:** Stream audio for a song.

**Enhancement:** If the requested song ID is an external ID (e.g., `ext-deezer-song-123456`), octo-fiesta will:
1. Download the song from the streaming provider
2. Save it to the download directory
3. Stream it to the client
4. The song becomes available locally for future requests

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Song ID (local or external) |

**Example:**
```
GET /rest/stream?id=ext-qobuz-song-12345678&u=user&p=pass&v=1.16.1&c=myapp
```

---

### `GET /rest/getSong`

**Description:** Get details for a specific song.

**Enhancement:** Supports external song IDs. Returns metadata from the streaming provider.

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Song ID (local or external) |

---

### `GET /rest/getAlbum`

**Description:** Get album details with track list.

**Enhancement:** 
- Supports external album IDs
- Local albums are enriched with missing tracks from streaming provider
- Returns complete track listing

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Album ID (local or external) |

---

### `GET /rest/getArtist`

**Description:** Get artist details with album list.

**Enhancement:**
- Supports external artist IDs
- Returns albums from streaming provider
- Merges with local albums when applicable

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Artist ID (local or external) |

---

### `GET /rest/getArtistInfo` and `GET /rest/getArtistInfo2`

**Description:** Get an artist's biography, images and similar artists.

**Enhancement:** Navidrome only lists the similar artists the library holds. The artists the provider finds similar are added after them, up to `count`, and open like any external artist. Navidrome lists the artists missing from the library under the id `-1` when the client asks for them with `includeNotPresent`, and those the provider also gives are replaced by the provider's. Turned off with `EXTERNAL_SIMILAR_ARTISTS=false`.

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Artist ID (local or external) |
| `count` | Maximum number of similar artists, 20 by default |

---

### `GET /rest/getSimilarSongs` and `GET /rest/getSimilarSongs2`

**Description:** Get songs similar to a song, an album or an artist. Clients call it when they start an instant mix or a radio.

**Enhancement:** The provider's own radio started from the same song or artist is mixed with the songs Navidrome finds in the library, one after the other, up to `count`. A library song is looked up on the provider by the download it came from, or by its ISRC, title and artist. An album starts the radio of its artist. The provider's songs Navidrome already gives are left out.

With `SIMILAR_SONGS_MODE=Provider`, a song, an album or an artist of the library gets the provider's radio alone, in its own order, as external ones always do. Navidrome's answer is only used when the provider has no radio. `SIMILAR_SONGS_MODE=Library` turns the provider's radio off.

Clients play the song a radio starts from first and remove it from the answer themselves, so the provider's copy of that song is left out. Under another id it would play twice. Every song played from the radio is downloaded. See [Supported Music Providers](Supported-Music-Providers#radios-and-similar-artists) for what each provider offers.

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Song, album or artist ID (local or external) |
| `count` | Maximum number of songs, 50 by default |

---

### `GET /rest/getCoverArt`

**Description:** Get cover art for songs, albums, or artists.

**Enhancement:** Proxies cover art for external content from streaming providers.

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Cover art ID (local or external) |
| `size` | Optional size in pixels |

---

### `GET /rest/star`

**Description:** Star (favorite) an item.

**Enhancement:** When starring an external playlist, octo-fiesta automatically:
1. Downloads all tracks in the playlist
2. Creates an M3U file in the playlists directory
3. Tracks are added to your library

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `id` | Item ID to star |
| `albumId` | Album ID to star |
| `artistId` | Artist ID to star |

Favorites are kept by Navidrome, which only knows the artists of the library. Starring an external artist stars the library artist of the same name, and the external artist page then shows it as starred. An artist the library does not have cannot be starred, and the client gets an error instead of a star that would be lost.

---

### `GET /rest/getPlaylist`

**Description:** Get a playlist and its songs.

**Enhancement:** An external playlist ID returns the provider playlist and its tracks. Other IDs are passed through to Navidrome.

---

### `GET /rest/createPlaylist` and `GET /rest/updatePlaylist`

**Description:** Create a playlist, replace its songs, or add songs to it.

**Enhancement:** External songs can be added like library songs. Those already downloaded are added right away. The others are downloaded in the background and added once the library scan has found them, so the client gets its answer at once and the song shows up in the playlist a little later. A restart of octo-fiesta in the meantime drops the songs still waiting.

---

## Pass-through Endpoints

All other Subsonic API endpoints are passed through to Navidrome unchanged:

- `GET /rest/ping`
- `GET /rest/getLicense`
- `GET /rest/getMusicFolders`
- `GET /rest/getIndexes`
- `GET /rest/getPlaylists`
- `GET /rest/deletePlaylist`
- `GET /rest/getStarred`
- `GET /rest/getRandomSongs`
- `GET /rest/scrobble`
- ... and all other standard Subsonic endpoints

---

## External ID Format

External (streaming provider) content uses typed IDs to distinguish from local content:

| Type | Format | Example |
|------|--------|---------|
| Song | `ext-{provider}-song-{id}` | `ext-deezer-song-123456` |
| Album | `ext-{provider}-album-{id}` | `ext-qobuz-album-789012` |
| Artist | `ext-{provider}-artist-{id}` | `ext-tidal-artist-12345` |
| Playlist | `ext-{provider}-playlist-{id}` | `ext-deezer-playlist-456789` |

**Providers:**
- `deezer` - Deezer content
- `qobuz` - Qobuz content  
- `tidal` - Tidal content
- `yandex` - Yandex Music content
- `applemusic` - Apple Music content
- `youtubemusic` - YouTube Music content

**Legacy format:** `ext-deezer-{id}` (assumes song type) is also supported for backward compatibility.

See [External ID Format](External-ID-Format) for more details.

---

## Response Format

octo-fiesta supports both XML and JSON response formats, matching Subsonic API specification:

```
# XML (default)
GET /rest/search3?query=test&u=user&p=pass&v=1.16.1&c=myapp

# JSON
GET /rest/search3?query=test&u=user&p=pass&v=1.16.1&c=myapp&f=json
```

---

## Authentication

octo-fiesta passes authentication through to Navidrome. Use your Navidrome credentials:

| Parameter | Description |
|-----------|-------------|
| `u` | Username |
| `p` | Password (plain text or hex-encoded) |
| `t` | Authentication token (alternative to password) |
| `s` | Salt (required with token auth) |
| `v` | API version |
| `c` | Client identifier |

---

## Error Handling

Errors follow the standard Subsonic API error format:

```xml
<subsonic-response status="failed" version="1.16.1">
  <error code="70" message="Song not found"/>
</subsonic-response>
```

Common error codes:
| Code | Description |
|------|-------------|
| `0` | Generic error |
| `10` | Required parameter missing |
| `40` | Wrong username or password |
| `50` | User not authorized |
| `70` | Data not found |
