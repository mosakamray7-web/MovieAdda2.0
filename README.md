# MovieAdda Android App

MovieAdda is an Android application built with Kotlin, Jetpack Compose and Media3. It includes movie and series browsing, a video player, favorites, settings, Live TV playlists, and Android TV navigation.

## Build APK with GitHub Actions

1. Open **Actions** in this repository.
2. Select **Build MovieAdda APK**.
3. Tap **Run workflow**.
4. Download the `MovieAdda-debug-apk` artifact after the workflow completes.

## Live TV

The Live TV module includes:
- Extended M3U playlist loading and parsing.
- Channel name, logo, group, TVG ID, User-Agent and Referer parsing.
- Country and category browsing.
- Channel search, favorites, refresh and in-memory playlist caching.
- Media3 playback integration.
- Android TV remote focus and navigation support.

The default playlist configuration is in `IptvRepository.kt`. Use only playlists and streams that you are authorized to access and distribute.

## App identity

- App label: MovieAdda
- Android application ID: `com.movieadda.app`
- Namespace: `com.movieadda.app`

## Build locally

```bash
./gradlew :app:assembleDebug
```

Requires JDK 17 and Android SDK Platform 36.

## License and third-party notices

See `LICENSE` and the relevant third-party dependency/font notices in the source tree. Preserve required copyright and license notices when redistributing this project.
