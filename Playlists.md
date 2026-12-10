# Playlists

This page explains how playlists work in octo-fiesta and their limitations.

---

## Overview

octo-fiesta supports discovering and downloading playlists from streaming providers (Deezer, Qobuz, Tidal, Yandex, and the SquidWTF Tidal backend). However, due to Subsonic API limitations, the way playlists are displayed and accessed differs from local playlists.

---

## How It Works

1. **Search**: Use global search in your Subsonic client to find playlists from Deezer, Qobuz, Tidal, or Yandex
2. **Star to Download**: When you "star" (favorite) an external playlist, octo-fiesta automatically downloads all tracks
3. **M3U Generation**: An M3U playlist file is created in `{DownloadPath}/playlists/` with relative paths to downloaded tracks
4. **Library Integration**: Downloaded tracks appear in your Navidrome library after a rescan

### Searching by link

A playlist whose name is too common to find can be found by pasting its link in the search box. The search then returns that playlist alone. Deezer links work, both `https://www.deezer.com/playlist/...` and the `https://link.deezer.com/s/...` links the app shares. Other providers can support their own links by implementing `GetPlaylistByUrlAsync` in their metadata service.

---

## Known Limitations

### Playlists Appear as Albums

Due to Subsonic API limitations, external playlists from streaming providers are returned as "albums" in search results. This means:

- Playlists appear at the **end of the album list** in search results
- Playlists display with a **music note icon** instead of an album cover
- Playlists are not shown in the dedicated "Playlists" tab of your client

This is a technical limitation of the Subsonic API, which does not support returning playlists in search results (`search3` endpoint).

### Playlist Tab Filtering

Most Subsonic clients cache the playlist list from the `getPlaylists` API call and filter locally. Since external playlists are not part of this cached list, they will not appear in:

- The dedicated "Playlists" tab
- Playlist dropdown menus
- Playlist filters

**Workaround**: Always use global search to find and access streaming provider playlists.

### SquidWTF Provider

The SquidWTF provider supports playlists only with the **Tidal backend**. The **Qobuz** backend does not, due to API limitations. If you need playlist functionality, use Deezer, Qobuz, Tidal, or Yandex directly with your own credentials.

---

## Playlist Files

When you star an external playlist, octo-fiesta creates an M3U file:

```
downloads/
└── playlists/
    ├── My Favorite Songs.m3u
    ├── Chill Vibes.m3u
    └── ...
```

### M3U Format

Playlist files use the extended M3U format:

```m3u
#EXTM3U
#PLAYLIST:My Favorite Songs
#EXTINF:325,Metallica - Enter Sandman
../Metallica/Metallica (1991)/01 - Enter Sandman.flac
#EXTINF:289,Nirvana - Smells Like Teen Spirit
../Nirvana/Nevermind (1991)/01 - Smells Like Teen Spirit.flac
```

Features:
- **Relative paths** for portability
- **Extended metadata** (duration, artist, title)
- **Compatible** with most music players

### Importing in Navidrome

To import M3U playlists in Navidrome:

1. Ensure the `playlists/` directory is within Navidrome's music folder
2. Configure Navidrome to scan for playlist files
3. Playlists will appear in Navidrome's playlist section after a library scan

---

## Configuration

### Enable/Disable Playlists

```env
ENABLE_EXTERNAL_PLAYLISTS=true  # default: true
```

Or in `appsettings.json`:

```json
{
  "Subsonic": {
    "EnableExternalPlaylists": true
  }
}
```

### Playlist Directory

```env
PLAYLISTS_DIRECTORY=playlists  # default: playlists
```

Or in `appsettings.json`:

```json
{
  "Subsonic": {
    "PlaylistsDirectory": "playlists"
  }
}
```

The directory is created inside your `DownloadPath`.

---

## Tips

1. **Use descriptive searches**: Search for playlist names or keywords like "chill", "workout", "80s hits"
2. **Check the album section**: Remember that playlists appear at the end of album results
3. **Look for the music note**: External playlists have a music note icon instead of cover art
4. **Star to download**: Starring a playlist triggers the download of all tracks
5. **Rescan Navidrome**: After downloading, trigger a library scan in Navidrome to see the new tracks
