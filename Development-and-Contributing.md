# Development & Contributing

This guide is for developers who want to contribute to octo-fiesta or understand its architecture.

---

## Prerequisites

- [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Git
- A code editor (VS Code, Visual Studio, Rider, etc.)

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/V1ck3s/octo-fiesta.git
cd octo-fiesta
```

### Restore Dependencies

```bash
dotnet restore
```

### Build

```bash
dotnet build
```

### Run Tests

```bash
dotnet test
```

### Run the Application

```bash
cd octo-fiesta
dotnet run
```

---

## Project Structure

```
octo-fiesta/
├── Controllers/
│   └── SubsonicController.cs              # Main API controller
├── Middleware/
│   ├── GlobalExceptionHandler.cs          # Global error handling
│   └── RequestBodyBufferingMiddleware.cs  # Request buffering
├── Models/
│   ├── Domain/                            # Domain entities
│   │   ├── Song.cs
│   │   ├── Album.cs
│   │   └── Artist.cs
│   ├── Settings/                          # Configuration models
│   │   ├── SubsonicSettings.cs
│   │   ├── DeezerSettings.cs
│   │   ├── QobuzSettings.cs
│   │   ├── TidalSettings.cs
│   │   ├── YandexSettings.cs
│   │   ├── AppleMusicSettings.cs
│   │   └── LyricsSettings.cs
│   ├── Download/                          # Download-related models
│   │   ├── DownloadInfo.cs
│   │   └── DownloadStatus.cs
│   ├── Search/
│   │   └── SearchResult.cs
│   ├── Tidal/                             # Tidal API response models
│   │   └── TidalApiResponses.cs
│   └── Subsonic/
│       ├── ExternalPlaylist.cs
│       └── ScanStatus.cs
├── Services/
│   ├── Common/                            # Shared services
│   │   ├── BaseDownloadService.cs         # Template method base class
│   │   ├── CacheCleanupService.cs         # Cache management
│   │   ├── Mp4DurationPatcher.cs          # MP4 duration fixups
│   │   ├── MultiSegmentHttpStream.cs      # Concatenates DASH segments into one stream
│   │   ├── TidalDashManifestParser.cs     # DASH MPD to ordered segment list
│   │   ├── PathHelper.cs                  # Path utilities
│   │   ├── PlaylistIdHelper.cs            # ID parsing
│   │   ├── QualityHelper.cs               # Quality utilities
│   │   ├── StringNormalizer.cs            # Title normalization for matching
│   │   ├── Result.cs                      # Result<T> pattern
│   │   └── Error.cs                       # Error types
│   ├── Deezer/                            # Deezer provider
│   │   ├── DeezerDownloadService.cs
│   │   ├── DeezerMetadataService.cs
│   │   └── DeezerStartupValidator.cs
│   ├── Qobuz/                             # Qobuz provider
│   │   ├── QobuzDownloadService.cs
│   │   ├── QobuzMetadataService.cs
│   │   ├── QobuzBundleService.cs
│   │   └── QobuzStartupValidator.cs
│   ├── Tidal/                             # Tidal provider (own account or hifi-api)
│   │   ├── ITidalApi.cs                   # Where the provider reads Tidal from
│   │   ├── TidalOfficialApi.cs            # Tidal's own API with the account's tokens
│   │   ├── TidalHifiApi.cs                # Self-hosted hifi-api instance
│   │   ├── TidalAuthService.cs            # Device flow, token renewal, country code
│   │   ├── TidalTokenStore.cs             # Persisted OAuth tokens
│   │   ├── TidalLoginCommand.cs           # --tidal-login helper
│   │   ├── TidalDownloadService.cs
│   │   ├── TidalMetadataService.cs
│   │   ├── TidalStreamDecryptor.cs        # AES-CTR for encrypted streams
│   │   └── TidalStartupValidator.cs
│   ├── Yandex/                            # Yandex Music provider
│   │   ├── YandexDownloadService.cs
│   │   ├── YandexMetadataService.cs
│   │   └── YandexStartupValidator.cs
│   ├── AppleMusic/                        # Apple Music provider, through alacarte
│   │   ├── AlacarteClient.cs              # alacarte's integration API
│   │   ├── AppleMusicDownloadService.cs   # Moves alacarte's files into the library
│   │   ├── AppleMusicMetadataService.cs
│   │   └── AppleMusicStartupValidator.cs
│   ├── YouTubeMusic/                      # YouTube Music provider, without an account
│   │   ├── YouTubeMusicClient.cs          # music.youtube.com's private API
│   │   ├── YouTubeMusicParser.cs          # Reads its search, album, artist and playlist pages
│   │   ├── YouTubeMusicDownloadService.cs # Streams through YoutubeExplode
│   │   ├── YouTubeMusicMetadataService.cs
│   │   └── YouTubeMusicStartupValidator.cs
│   ├── Lyrics/                            # Synced lyrics (LRCLIB)
│   ├── Local/                             # Local library
│   │   ├── ILocalLibraryService.cs
│   │   └── LocalLibraryService.cs
│   ├── Subsonic/                          # Subsonic API logic
│   │   ├── SubsonicProxyService.cs        # Request proxying
│   │   ├── SubsonicModelMapper.cs         # Model mapping
│   │   ├── SubsonicRequestParser.cs       # Request parsing
│   │   ├── SubsonicResponseBuilder.cs     # Response building
│   │   └── PlaylistSyncService.cs         # Playlist synchronization
│   ├── Validation/                        # Startup validation
│   │   ├── IStartupValidator.cs
│   │   ├── BaseStartupValidator.cs
│   │   ├── SubsonicStartupValidator.cs
│   │   ├── StartupValidationOrchestrator.cs
│   │   └── ValidationResult.cs
│   ├── IDownloadService.cs                # Download interface
│   ├── IMusicMetadataService.cs           # Metadata interface
│   └── StartupValidationService.cs
├── Program.cs                             # Application entry point
├── appsettings.json                       # Configuration
└── appsettings.Development.json           # Dev configuration

octo-fiesta.Tests/
├── DeezerDownloadServiceTests.cs
├── DeezerMetadataServiceTests.cs
├── QobuzDownloadServiceTests.cs
├── QobuzMetadataServiceTests.cs
├── LocalLibraryServiceTests.cs
├── PlaylistIdHelperTests.cs
├── QualityHelperTests.cs
├── SubsonicModelMapperTests.cs
├── SubsonicProxyServiceTests.cs
├── SubsonicRequestParserTests.cs
└── SubsonicResponseBuilderTests.cs
```

---

## Architecture

### Key Design Patterns

#### 1. Provider Abstraction

Music providers implement common interfaces:

```csharp
public interface IDownloadService
{
    Task<Result<DownloadInfo>> DownloadSongAsync(string songId);
}

public interface IMusicMetadataService
{
    Task<SearchResult> SearchAsync(string query);
    Task<Song?> GetSongAsync(string songId);
    Task<Album?> GetAlbumAsync(string albumId);
    Task<Artist?> GetArtistAsync(string artistId);
}
```

#### 2. Result Pattern

Operations return `Result<T>` for explicit error handling:

```csharp
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public Error? Error { get; }
}
```

#### 3. Template Method Pattern

`BaseDownloadService` provides common download logic with provider-specific hooks:

```csharp
public abstract class BaseDownloadService
{
    protected abstract Task<Stream> GetAudioStreamAsync(string songId);
    protected abstract Task<Song> GetSongMetadataAsync(string songId);
    // Common logic in base class
}
```

---

## Dependencies

| Package | Purpose |
|---------|---------|
| BouncyCastle.Cryptography | Blowfish decryption for Deezer streams |
| TagLibSharp | ID3 tag and cover art embedding |
| Swashbuckle.AspNetCore | Swagger/OpenAPI documentation |
| xUnit | Unit testing framework |
| Moq | Mocking library for tests |
| FluentAssertions | Fluent assertion library |

---

## Adding a New Provider

To add a new music streaming provider:

1. **Create Models** in `Models/`:
   ```csharp
   // Models/Settings/NewProviderSettings.cs
   public class NewProviderSettings
   {
       public string ApiKey { get; set; }
       public string Quality { get; set; }
   }
   ```

2. **Implement Services** in `Services/NewProvider/`:
   ```csharp
   // NewProviderMetadataService.cs
   public class NewProviderMetadataService : IMusicMetadataService
   {
       // Implement search, getSong, getAlbum, getArtist
       // Optional: GetAlbumByBarcodeAsync, GetPlaylistByUrlAsync for pasted playlist links
   }
   
   // NewProviderDownloadService.cs
   public class NewProviderDownloadService : BaseDownloadService
   {
       // Implement provider-specific download logic
   }
   
   // NewProviderStartupValidator.cs
   public class NewProviderStartupValidator : BaseStartupValidator
   {
       // Implement credential validation
   }
   ```

3. **Register in DI** in `Program.cs`:
   ```csharp
   case MusicService.NewProvider:
       builder.Services.AddSingleton<IMusicMetadataService, NewProviderMetadataService>();
       builder.Services.AddSingleton<IDownloadService, NewProviderDownloadService>();
       break;
   ```

4. **Add Configuration** to `appsettings.json`:
   ```json
   {
     "NewProvider": {
       "ApiKey": "",
       "Quality": "FLAC"
     }
   }
   ```

5. **Write Tests** in `octo-fiesta.Tests/`:
   ```csharp
   public class NewProviderDownloadServiceTests
   {
       // Test download functionality
   }
   ```

---

## Testing

### Run All Tests

```bash
dotnet test
```

### Run Specific Test Class

```bash
dotnet test --filter "FullyQualifiedName~DeezerDownloadServiceTests"
```

### Run with Coverage

```bash
dotnet test --collect:"XPlat Code Coverage"
```

---

## Code Style

- Follow C# naming conventions
- Use meaningful variable and method names
- Add XML documentation for public APIs
- Keep methods focused and small
- Write unit tests for new functionality

---

## Pull Request Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Write/update tests
5. Ensure all tests pass (`dotnet test`)
6. Commit with meaningful messages
7. Push to your fork
8. Open a Pull Request

### Commit Message Format

Use conventional commits:

```
feat: add support for new provider
fix: handle empty search results
refactor: extract common download logic
test: add tests for playlist parsing
docs: update installation guide
```

---

## Reporting Issues

When reporting issues, please include:

- octo-fiesta version
- .NET version
- Operating system
- Steps to reproduce
- Expected vs actual behavior
- Relevant logs (sanitize credentials!)

---

## License

This project is licensed under GPL-3.0. By contributing, you agree that your contributions will be licensed under the same license.
