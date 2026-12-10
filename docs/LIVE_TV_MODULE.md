# MovieAdda Live TV module

This module is part of the Android app and is wired into the main navigation.

## Main components

- `data/repository/IptvRepository.kt` — downloads public extended-M3U playlists, parses channel metadata and stream URLs, and keeps an in-memory playlist cache.
- `data/model/TvChannel.kt` — channel model and browse modes.
- `data/model/FavoriteChannel.kt` — serializable favorite-channel records.
- `ui/tv/LiveTvViewModel.kt` — playlist loading, country/category selection, search, refresh and favorite state.
- `screens/LiveTvScreen.kt` — mobile Live TV screen and channel selection.
- `screens/TvLiveTvContent.kt` — Android TV layout and remote-focus behavior.
- `screens/TvFavoritesContent.kt` and `screens/TvCategoryIcons.kt` — TV favorites and category visuals.
- `utils/StorageUtils.kt` — local persistence for favorite channels.
- `navigation/AppNavigation.kt`, `navigation/TvFocus.kt`, and TV focus components — navigation and remote-control focus behavior.
- `VideoPlayerActivity.kt` — Media3 playback entry point used when a channel is selected.

## Playlist sources configured by the source project

- `https://iptv-org.github.io/iptv/languages/fas.m3u` — default language playlist.
- `https://iptv-org.github.io/iptv/index.country.m3u` — country-grouped playlist.
- `https://iptv-org.github.io/iptv/index.m3u` — category-grouped playlist.

The parser reads `tvg-id`, `tvg-logo`, `group-title`, optional User-Agent and Referer metadata, plus `#EXTVLCOPT` User-Agent/Referer directives.

## Playback and permissions

The app uses Android Media3 ExoPlayer with HLS/DASH support. Playlist entries are third-party URLs; availability, geography, and distribution rights are determined by each provider. Only use channels and stream URLs that you are authorized to access and redistribute.
