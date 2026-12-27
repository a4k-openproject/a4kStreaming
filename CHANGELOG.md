* [v1.75.1](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.75.1):
  * Subtitles settings: the Podnadpisi switch is gone, as the site is offline
* [v1.75.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.75.0):
  * Skip intro, Skip recap and the credits now show a button by default; settings on Auto move to Button once, and Auto can be picked again
  * Next episode shows near the end even when the credits time is not known, and goes away after a minute; Skip intro and Skip recap go away after 15 seconds
  * Next episode starts at once from the source closest to the previous episode's: the same release first, then the closest quality
  * A wrong credits time near the start of an episode no longer jumps to the next one
* [v1.74.1](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.74.1):
  * Long-press on a card or an episode opens the add-on's own menu, on Home, Browse, Search and the series page
  * Info on a card opens its details
  * Reset resume progress no longer shows an error
* [v1.74.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.74.0):
  * Settings window redesigned for the TV: grouped categories, value chips, Left/Right to change a value, one line of help
  * A Subtitles section: one switch (On, Forced only, Off), preferred and second language, look and timing, a4kSubtitles providers and an Install a4kSubtitles button
  * Series page opens on the next episode to watch; OK on a season opens it, and the open season stays marked
  * Windows close at once and stay responsive while a request is still running; nothing new opens while a video is starting
  * Continue Watching and Kodi setup mode save safely; Resume from skips a point too close to the end
  * The a4kStreaming repository add-on 1.0.3 updates itself and lists a4kSubtitles
* [v1.73.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.73.0):
  * Fixes Kodi 21 closing by itself after a video, when returning to the home screen
  * Continue Watching row on Home, resume bars on cards, and Resume or Start over when you play
  * Back from a video stops it and keeps its place (setting: Back stops playback)
  * Debrid window: Premiumize downloads and cloud, live; a source waiting for its download can open it
  * A settings window of its own, with grouped categories and masked keys
  * Kodi setup mode: Kodi opens into a4kStreaming, its home shows only it, menu sounds off, and it reverts exactly
  * One loading indicator over the add-on's windows; the classic list interface is gone
* [v1.72.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.72.0):
  * Quick sources: cached sources show in about 2 seconds, with "Search all providers" for the full search
  * Skip intro and Skip recap buttons, and a Next episode countdown at the credits (Auto, Button or Off in settings)
  * Series page: episode cards with rating, air date and runtime, a plot panel for the focused episode, season marks
  * Cards show runtime, a watched check and TV season count with ended or ongoing state
  * Trailer button opens a picker when there is more than one video
  * Simpler ··· menu: Rate, watchlist, IMDb lists, More Like This, Mark show watched
  * Source list: Pick file manually, Search again for remembered results, uncached sources download to Premiumize and play when ready
  * New setting: Remembered searches
  * Smoother loading animation and a refreshed icon
* [v1.71.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.71.0):
  * Top menu on Up: Watch Now, Movies, TV Shows, Animations, Animated TV, Reality, Search and settings
  * Search window with an on-screen keyboard, type/genre/era/rating/country filters and live results
  * Year chips on Up over the category grids
  * Animated loader in place of the busy spinner and the empty home page at start
  * Person page works without an IMDb login
  * Focused posters show at once, captions are no longer clipped
  * New Appearance settings: home rows, My List, category tabs, hero rotation and row order
* [v1.70.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.70.0):
  * New interface, designed for the TV:
    * Home: a rotating top shelf of trending movies, Trending Movies and TV Shows rows, Watchlist and Browse tiles
    * Title detail: backdrop, ratings, plot, Play/Trailer/More buttons, cast and crew, seasons and episodes
    * Browse grid for lists, search, years, more like this and known for, with paging
    * Sheets for title menus, source selection and source search progress
  * Faster browsing:
    * Home rows load in parallel and are prepared in the background after KODI starts
    * Title details are requested while a title keeps focus, the next page while scrolling near the end
    * Public listings are kept on disk, personal ones are always fresh
  * New setting: Interface (Windows or Classic), Classic keeps the previous listings
  * Provider install accepts the install choice from a plugin URL
* [v1.69.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.69.0):
  * Requires KODI 20 or newer
  * Faster source search:
    * Provider searches start at once and cancelling stops the pending ones
    * New setting: Source search time limit (default 40s), results found so far are shown
    * Progress shows found results, time left and finished/pending providers
    * One batched debrid cache check per search
    * Cached/uncached status is refreshed every time a title is reopened
    * Sources missing a title word sort last, sources naming the episode sort first
  * New context menu:
    * Refresh sources
  * A dead resolved link moves on to the next source instead of failing in the player
  * Faster IMDb browsing:
    * Public lists are kept for 30 min and refreshed in the background
    * Fewer requests for long shows, known-for titles and Trakt sync
    * Artwork is requested near display size
    * Episode still frames as fanart
  * Write actions (rate, watchlist, lists) are never cached and clear the cached IMDb pages
  * Retry IMDb requests on temporary errors
  * Remove AllDebrid support
  * Fix H.264 codec label, audio channels and next-day episode dates

* [v1.68.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.68.0):
  * Fix trailers

* [v1.67.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.67.0):
  * New browsing options:
    * Trending Animations
    * Trending Animation TV Series
    * Trending Reality TV Series

* [v1.66.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.66.0):
  * Browser popular Movies and TV Shows separately

* [v1.65.1](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.65.1):
  * Size should be prefered over HDR bitness info

* [v1.65.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.65.0):
  * Update source order to prefer H265 and HDR over size

* [v1.64.1](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.64.1):
  * Fix settings label

* [v1.64.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.64.0):
  * Remove RD support

* [v1.63.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.63.0):
  * Fix episode browsing for some seasons with incomplete meta

* [v1.62.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.62.0):
  * Reduce cache ttl to 5s and remove cache auto refresh

* [v1.61.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.61.0):
  * Fix trailers

* [v1.60.1](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.60.1):
  * Disable cache for trailers

* [v1.60.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.60.0):
  * Add generic requests caching to speedup browsing

* [v1.59.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.59.0):
  * Remove deprecated usages ListItem methods

* [v1.58.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.58.0):
  * Improve episode auto-selection from season/packs

* [v1.57.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.57.0):
  * New context menu:
    * IMDB: Choose Trailer - allows to choose a trailer video from the list of available ones

* [v1.56.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.56.0):
  * Remember last selected result until the list changes
  * Increase cache size

* [v1.55.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.55.0):
  * Proper fix for Dolby Vision detection and other result title clean improvements

* [v1.54.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.54.0):
  * More improvements on episode auto-selection from season/packs

* [v1.53.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.53.0):
  * Improve episode auto-selection from packs

* [v1.52.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.52.0):
  * Fix Dolby Vision detection
  * Fix title clean up eating some letters
  * Increase default request timeout to 60 seconds
  * Remove the "recommended" provider option

* [v1.51.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.51.0):
  * New context menu option for forcing file selection

* [v1.50.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.50.0):
  * Fix goto for KODI 20
  * More retries on requests errors

* [v1.49.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.49.0):
  * Fix not all episodes showing in some cases

* [v1.48.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.48.0):
  * Support KODI 20

* [v1.47.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.47.0):
  * Prevent recursion on cache miss and autoplay on

* [v1.46.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.46.0):
  * Fix trailers

* [v1.45.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.45.0):
  * Fix some cases when season browsing is not showing all episodes
  * Fix trailers search failing when leaving KODI open for some time

* [v1.44.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.44.0):
  * Fix season watch status

* [v1.43.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.43.0):
  * Fix trailers (2nd attempt)

* [v1.42.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.42.0):
  * Update episodes date ranges

* [v1.41.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.41.0):
  * Fix trailers

* [v1.40.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.40.0):
  * Fix issue when searching returns no results

* [v1.39.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.39.0):
  * Handle season browsing issue when IMDB returns start episode date after the end episode date
  * Fix issue when searching with upper case first letter

* [v1.38.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.38.0):
  * Dolby Vision stream detection and filtering (DV sources disabled by default)

* [v1.37.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.37.0):
  * .m2ts resolve support for RD

* [v1.36.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.36.0):
  * Change RD resolve order

* [v1.35.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.35.0):
  * Improve title result size calculation

* [v1.34.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.34.0):
  * Add movie results max size filter

* [v1.33.1](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.33.1):
  * Fix py3 issue

* [v1.33.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.33.0):
  * Add recommended providers usage for general speedup

* [v1.32.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.32.0):
  * Back navigation from source files browsing 

* [v1.31.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.31.0):
  * Source select dialog now pre-selects first result
  * When the Debrid resolve fails, show the source select dialog with the last selected source pre-selected
  * Allow to resolve archives for streaming from RD

* [v1.30.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.30.0):
  * RealDebrid resolving improvements

* [v1.29.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.29.0):
  * Improve actor browsing. Remove non-relevent titles and include TV Shows.

* [v1.28.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.28.0):
  * Small fix to handle meta mismatch between season's episode vs episode's release date

* [v1.27.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.27.0):
  * Fix browsing seasons of some shows with incomplete meta for future works

* [v1.26.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.26.0):
  * Handle meta issues where an older episode has newer release date

* [v1.25.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.25.0):
  * Additional requests error handling

* [v1.24.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.24.0):
  * Improve Actor/Actress/Director titles browsing

* [v1.23.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.23.0):
  * Fix force select context menu

* [v1.22.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.22.0):
  * Improve episode thumbnail meta

* [v1.21.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.21.0):
  * Fix seasons year

* [v1.20.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.20.0):
  * Pass episodes country meta to the provider
  * Use only last episodes release date for season ranges

* [v1.19.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.19.0):
  * Fix PM browsing in KODI 18 - redefining variable from scope

* [v1.18.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.18.0):
  * Show only video files in Premiumize folder browsing by default - allows using "Play from here" KODI context menu to play the files sequentially
  * New context menu:
    * Premiumize: All Files - available on PM folders, allows browsing without filters

* [v1.17.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.17.0):
  * Support subtitles from Premiumize files browsing if located next to video file with same name

* [v1.16.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.16.0):
  * New settings:
    * Autoplay - instead of showing source select, auto choose the first source that resolves
  * New context menu:
    * Force source select - only available when Autoplay is enabled
  * Add more episode auto selection checks
  * Allow browsing cast and crew to find titles which they are known for (This is new API which currently returns test results)

* [v1.15.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.15.0):
  * Add RD expired notification

* [v1.14.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.14.0):
  * Fix hash check issues

* [v1.13.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.13.0):
  * Allow "More like this" to be used without IMMDb token
  * Add more TVShows info on titles listing
  * Add "Cast and Crew" context menu on TVShows
  * Show notification if the specified quality filter is being ignored when no results are left after it

* [v1.12.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.12.0):
  * Ensure character casing matches on debrid check

* [v1.11.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.11.0):
  * Add support for provider's own caching

* [v1.10.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.10.0):
  * Remove TVShow item from season listing
  * Add episode title template without number

* [v1.9.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.9.0):
  * Add watched indication to TVShow title in season's listing when all seasons are watched
  * Include director, writer, cast, country and studio meta in general title views

* [v1.8.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.8.0):
  * Ignore sample videos in RD's resolve files selection

* [v1.7.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.7.0):
  * Speedup source searching for episodes from still airing seasons

* [v1.6.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.6.0):
  * Improve episode selection matching

* [v1.5.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.5.0):
  * When poster and thumb are the same use the same size for them
  * Fix poster aspect ratio in some skins

* [v1.4.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.4.0):
  * Fix titles do not have poster in AURA skin

* [v1.3.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.3.0):
  * New settings:
    * Max quality of sources

* [v1.2.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.2.0):
  * Prompt for episode selection for uncomplete packs with single video

* [v1.1.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.1.0):
  * Fix episode auto selection being skipped for some results

* [v1.0.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-1.0.0):
  * Fix TV Specials not being shown in search and other views
  * Increase Cast And Crew view limit
  * PM support for deleting files/folders/transfers and clearing finished transfers

* [v0.26.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.26.0):
  * AllDebrid and RealDebrid:
    * Cloud browsing
    * Deleting transfers
    * Caching additional sources

* [v0.25.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.25.0):
  * AllDebrid support

* [v0.24.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.24.0):
  * Reduce file size filter
  * Remove debug logs

* [v0.23.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.23.0):
  * RealDebrid support

* [v0.22.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.22.0):
  * New context menu:
    * Trailer
    * Add sources - Used to cache new sources to debrid
  * Option to cache sources if none are found
  * Add debrid transfers browsing
  * Fix issue of not finding enough sources for movie titles from the Search menu

* [v0.21.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.21.0):
  * Add debrid files browsing and streaming

* [v0.20.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.20.0):
  * Fix missing seasons meta breaking tvshow source search

* [v0.19.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.19.0):
  * Remove the extra info view on title click
  * New context menu:
    * Cast and Crew - Showing the extra info view
  * New settings:
    * Season title template
    * Episode title template
  * Cache last title for the play by id action to speedup usage from TheMovieDb Helper

* [v0.18.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.18.0):
  * Fix poster transform twice

* [v0.17.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.17.0):
  * Support play action with an id only
  * Add player meta json for tmdb helper

* [v0.16.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.16.0):
  * Fix more like this context menu for KODI 19
  * More patterns for episode auto selection

* [v0.15.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.15.0):
  * Select proper image for episode thumbnail
  * Add one more pattern for episode auto selection

* [v0.14.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.14.0):
  * Fix provider having removed sources

* [v0.13.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.13.0):
  * Update cached results time each time they are used

* [v0.12.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.12.0):
  * Show proper error notification when invalid IMDb token is set

* [v0.11.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.11.0):
  * Fix provider init

* [v0.10.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.10.0):
  * Fix view mode switching on cancellation
  * Use bytes format for json parsing (speeds up some results loading)

* [v0.9.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.9.0):
  * Fix setting update needs addon reinitialization

* [v0.8.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.8.0):
  * Fix auto video selection in KODI 19

* [v0.7.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.7.0):
  * Fix KODI 19 Matrix support
  * Speedup list items creation

* [v0.6.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.6.0):
  * Improve auto episode selection from packs

* [v0.5.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.5.0):
  * New context menu:
    * More like this - Showing similar titles

* [v0.4.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.4.0):
  * Update description

* [v0.3.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.3.0):
  * Fix browsing shows which do not have any episodes with release dates
  * Fix some titles being filtered out

* [v0.2.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.2.0):
  * Speedup loading by removing query for watchlist status
  * Order lists by date added (desc)
  * Add separate setting for lists page size
  * Improve posters quality
  * Improve cast for movies

* [v0.1.0](https://github.com/newt-sc/a4kStreaming/releases/tag/plugin.video.a4kstreaming%2Fplugin.video.a4kstreaming-0.1.0):
  * IMDb:
    * Authentication via cookie
    * Browsing for titles
      * Trending
      * Fan Favourites
      * Recommended
      * Discover by Year
    * Browsing Shows
      * Seasons
      * Season episodes
    * Lists
    * Watchlist
    * Search for titles or people
    * Mark as watched/unwatched (by rating/unrating a title)
      * Auto mark as watched when played more than 90 percents
    * Add/Remove to/from list
    * Artwork for posters, thumbnails and fanart
    * Trailers
    * Rate/Unrate titles
  * Provider support
    * Install
    * Manage
    * Auto update
    * Caching of results
  * Debrid support
    * Premiumize
  * Misc
    * Migrate watched titles from Trakt.tv to IMDb (via rating)
    * Migrate movies and shows collection from Trakt.tv to IMDb custom lists
