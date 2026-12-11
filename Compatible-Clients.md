# Compatible Clients

octo-fiesta works with any Subsonic-compatible client. This page lists tested clients and their compatibility status.

---

## Fully Compatible

### Desktop

| Client | Platform | Notes |
|--------|----------|-------|
| [Aonsoku](https://github.com/victoralvesf/aonsoku) | Web | Excellent compatibility, recommended for testing |
| [Feishin](https://github.com/jeffvli/feishin) | Windows, macOS, Linux | Use **Subsonic** protocol (not Navidrome) when adding the server |
| [Supersonic](https://github.com/dweymouth/supersonic) | Windows, macOS, Linux | Modern Go-based client |
| [Subplayer](https://github.com/peguerosdc/subplayer) | Web | Lightweight web player |
| [Aurial](https://github.com/shrimpza/aurial) | Web | Simple web-based player |
| [NaviBeat](https://navibeat.app) | Windows, macOS, Linux |  |
| [Navis](https://github.com/Porthorion/Navis) | Windows, macOS, Linux |  |
| [Rufin](https://github.com/rufin-app/rufin) | Windows, macOS, Linux | Global search needs version 0.10.0 or later. Enable it in Appearance > Sidebar Items > Search |

### Android

| Client | Notes |
|--------|-------|
| [Navic](https://github.com/paigely/Navic) | Modern Material 3 Expressive client (also available on iOS) |
| [Tempus](https://github.com/eddyizm/tempus) | Open-source Android client |
| [Substreamer](https://substreamerapp.com/) | Feature-rich Android app |
| [Yuzic](https://github.com/yuzicapp/yuzic) |  |
| [Wavio](https://github.com/Joel-Mercier/wavio) |  |
| [Navis](https://github.com/Porthorion/Navis) |  |
| [NaviBeat](https://navibeat.app) |  |
| [Rufin](https://github.com/rufin-app/rufin) | Also available on desktop |

### iOS

| Client | Notes |
|--------|-------|
| [Navic](https://github.com/paigely/Navic) | Modern Material 3 Expressive client (also available on Android) |
| [Narjo](https://www.reddit.com/r/NarjoApp/) | Community-driven iOS client |
| [BeatsX](https://apps.apple.com/app/beatsx-a-subsonic-client/id6740871790) | Modern iOS Subsonic client |
| [Yuzic](https://github.com/yuzicapp/yuzic) |  |
| [NaviBeat](https://navibeat.app) |  |

---

## Incompatible Clients

These clients are **not compatible** with octo-fiesta due to architectural limitations (offline-first architecture, client-side search caching, etc.):

| Client | Platform | Reason |
|--------|----------|--------|
| [Symfonium](https://symfonium.app/) | Android | Offline-first architecture, never queries server for searches. [Details](https://support.symfonium.app/t/suggestions-on-search-function/1121/) |
| [Chora](https://github.com/CraftWorksMC/Chora) | Android | Client-side search, does not use server search API |

---

## Client Configuration

### Connection Settings

When configuring your Subsonic client, use these settings:

| Setting | Value |
|---------|-------|
| Server URL | `http://your-octo-fiesta-host:5274` |
| Username | Your Navidrome username |
| Password | Your Navidrome password |

octo-fiesta acts as a transparent proxy - it passes through authentication to your Navidrome server.

### Recommended Settings

For the best experience with octo-fiesta:

1. **Enable server-side search** - This ensures searches query octo-fiesta instead of using cached results
2. **Disable offline mode** - Offline modes bypass the server, preventing streaming provider integration
3. **Set quality to "Original"** - Let octo-fiesta handle quality selection based on your configuration

Items from streaming services display a small provider badge next to the title, such as `DEEZER`, `QOBUZ`, `TIDAL`, `YANDEX` or `SQUIDWTF`, to distinguish them from local music. These badges do not imply that every provider was tested.

iOS, iPadOS, macOS and tvOS share the same Subsonic client. The reported tests were performed on iOS only. Linux, Windows and Android have not been tested.

---

## Known Limitations

### Playlist Tab Filtering

Most Subsonic clients cache the playlist list from `getPlaylists` and filter locally. External playlists from streaming providers appear in:
- Global search results (via `search3`)
- Direct playlist URLs

But may **not** appear in:
- The dedicated "Playlists" tab (due to client-side filtering)

**Workaround**: Use global search to find and access streaming provider playlists.

### Scrobbling

octo-fiesta forwards scrobbles to Navidrome for tracks in your library, including streaming tracks once they are downloaded. A track that is not in the library yet, still downloading or played from the cache, has no Navidrome entry, so its scrobble is dropped. Configure scrobbling (Last.fm, ListenBrainz) in your client if every play has to count.

---

## Testing Your Client

To verify your client works correctly with octo-fiesta:

1. **Search test**: Search for an artist/song that exists only on your streaming provider (not in your local library)
2. **Playback test**: Play a track from search results - it should download and stream
3. **Library test**: Check that the downloaded track appears in your library after Navidrome rescans

If all three tests pass, your client is fully compatible!

---

## Contributing

Tested a client not listed here? Please:
- Open an issue on [GitHub](https://github.com/V1ck3s/octo-fiesta/issues) with your findings
- Or submit a pull request to update this page

Include:
- Client name and version
- Platform (Windows, macOS, Linux, Android, iOS, Web)
- Compatibility status (fully compatible, partially compatible, incompatible)
- Any specific notes or workarounds
