# Change Log
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [6.3.1] - 2026-12-29

### Added
- Ruby 4.1 in the CI test matrix. No code changes.

## [6.3.0] - 2026-11-03

### Changed
- Uses cinebase 5.10. `NFF` titles name the Norwich Film Festival, which Cinema City hosts.
- `+ Mulled Wine and Carols` screenings are the plain film, with the `mulled_wine` variant.

## [6.2.0] - 2026-11-03

### Changed
- Uses cinebase 5.9: performances take the raw `title:`, so audience labels become variants, and series prefixes such as `Met Opera:` become the performance's `event`.
- National Theatre Live and Bolshoi screenings are named `National Theatre Live: ` and `Bolshoi Ballet: `, the prefixes cinebase moves to `event`.

### Fixed
- `Harbour Highlights: Arrival 10th Anniversary` is now `Arrival`.
- `Little Theatre's 90th - Mr. Deeds Goes to Town` and `Little Theatre's 90th Anniversary: The Third Man` lose the birthday prefix.
- `The Devils + Live Q+A with Mark Kermode` and `A Long Winter Livestream Q+A` lose the Q&A.
- `The Trip to the Northern Lights: Broadcast Q&A` and `…: Preview and Q&A` are now `The Trip to the Northern Lights`.
- `Book Club: Elif Shafak In Conversation-Broadcast` loses `-Broadcast`.
- `Raise The Red Lantern 1991` loses its trailing release year. Years before 2020, after a word other than "of", are removed, so `Blade Runner 2049`, `1917` and `2046` keep theirs.

## [6.1.0] - 2026-10-31

### Added
- `Cinema#latitude` and `Cinema#longitude` as Floats in decimal degrees, from the Vista sites response. They are `nil` when a site has no location or sits at 0, 0.
- `PicturehouseUk.ensure_token!` fetches a guest token only when there is none or it expires within an hour, and `PicturehouseUk.token_expires_at` reads its expiry. Both come from cinebase's `Vista::TokenHolder`.

### Changed
- A token the API rejects is cleared from `PicturehouseUk.token`, so the next `ensure_token!` fetches a fresh one.
- Requires cinebase 5.6.

## [6.0.1] - 2026-10-22

### Changed
- Reuse one Vista client, and so one kept-alive connection, for all requests until the token changes, instead of opening a TLS connection for every request. Requires cinebase 5.5.

## [6.0.0] - 2026-10-22

### Changed
- Retrieve cinemas and performances from the Vista API behind picturehouses.com, as cineworld_uk and odeon_uk do, instead of scraping HTML pages and the `get-movies-ajax` endpoint.
- **BREAKING**: Cinema ids are Vista site ids, zero-padded strings such as `'019'` for Duke's at Komedia, instead of page slugs such as `'duke-s-at-komedia'`.
- **BREAKING**: `Performance.at` accepts inclusive `from:` and `to:` business dates, defaulting to today in London and the following 13 days. One request per day.
- **BREAKING**: Require cinebase 5.4, and so Ruby 3.3 or newer. Nokogiri is no longer needed.
- `Cinema#adr` comes from the API's address lines; `region` is no longer given. `Cinema#url` points at the current cinema pages.
- Film titles also use cinebase's common rules and lose `Dog-Friendly -`, `Relaxed-Screening:`, `LMF Presents:`, `Green Screen:` and `FFQ:` prefixes.
- Tests use hand-written fixtures in place of recorded pages and API responses.

### Added
- `PicturehouseUk.token` and `PicturehouseUk.acquire_token!`, with platform gems that bundle curl-impersonate 2.2.3.
- `Performance#film_year`, `#subtitled?` and `#festival`.
- Variants from the current Vista attributes: `audio_described`, `baby`, `kids`, `q&a`, `relaxed`, `senior`, `subtitled` and `arts`.
- Live API shape tests that check real responses without storing them.

### Fixed
- Performance times were London local times labelled as UTC, an hour out during British Summer Time. They now use Vista's explicit offsets.
- Booking links used the cinema slug and now use Vista's showtime id, as in `https://web.picturehouses.com/order/showtimes/019-41632/seats`.
- Performances could include other cinemas' films returned by the old endpoint.
- Unit tests failed under Minitest 6, which moved `stub` into `minitest-mock`.

### Removed
- HTML scraping, the `fixtures` rake task, and live tests in CI.

## [5.0.0] - 2025-10-31

### Added
- JSON API client for fetching performance data from `/api/get-movies-ajax` endpoint
- `PicturehouseUk::Internal::Api` for making API requests
- `PicturehouseUk::Internal::Parser::Screenings` for parsing JSON responses (replaced old HTML parser)
- Comprehensive tests for JSON API functionality
- Sample JSON fixtures for testing

### Changed
- `Performance.at()` now uses JSON API instead of HTML parsing
- Improved variant detection (arts, baby, kids, senior, imax)
- Booking URLs now use Vista format: `https://web.picturehouses.com/order/showtimes/{cinema_id}-{session_id}/seats`
- Enhanced 3D film detection from both title and attributes
- Increased test coverage to 98.65%

### Removed
- Old HTML parser `Parser::Screenings` (completely replaced with JSON API version)
- Test file for old HTML parser

### Technical Details
- The Picturehouse website now dynamically populates screening data via AJAX calls to their JSON API
- The `#show_all_date_list` div is populated client-side with data from the API endpoint
- HTML parsing approach replaced with direct API consumption for better reliability

## 4.0.0 - 2016-02-10

The cinebase standardisation release.

### Added
- cinebase

### Removed
- Remove film concept

### Changes
- New `rake fixtures` command and implementation
- TitleSanitizer uses `cinebase`
- Cinema uses `cinebase`
- Screening becomes Performance
- Performance uses `cinebase`
- Badges in SVG

## [3.0.14] - 2015-05-17

### Fixed
- Films for the following year incorrectly dated

### Changed
- Internal date calculation method changed for screenings

## [3.0.13] - 2015-05-06

### Added
- title sanitizer for Bolshoi Ballet

## [3.0.12] - 2015-05-03

### Fixed
- no duplicate 'arts' for NT Live

## [3.0.11] - 2015-05-03

### Added
- Variants work. 'arts', 'baby', 'kids', 'imax', 'senior'
- Test for screening booking urls
- Test for screenings at National Museum IMAX picturehouse

## [3.0.10] - 2015-04-12

### Changed
- Use 'NT Live'

## [3.0.9] - 2015-04-12

### Fixed
- Date parsing was busted, it's not anymore

### Changed
- Better use of Struct

## [3.0.8] - 2015-04-07

### Fixed
- Screening parsing broken by HTML change

## [3.0.7] - 2015-04-05

### Added
- Defensive behaviour for 'upcoming' cinemas with no address

## [3.0.6] - 2015-03-20

### Added
- title sanitization for R18, N/A and (Theatre)

## [3.0.5] - 2015-03-19

### Fixed
- tests for website class
- updated fixtures
- loosened parsers to allow for sold out performances

## [3.0.4] - 2015-02-17

### Fixed
- do not verify SSL

## [3.0.3] - 2015-02-17

### Fixed
- Actually require OpenSSL

## [3.0.2] - 2015-02-17

### Fixed
- SSL everywhere

## [3.0.1] - 2015-02-16

### Fixed
- bug in parsing variants

## [3.0.0] - 2015-02-15

### Fixed
- the whole damn parsing, we now look at picturehouses.com

## [2.0.5] - 2015-01-03

### Added
- parents and babies screening title
- subtitled screening

## [2.0.4] - 2015-01-01

### Added
- remove imax from film title
- remove 'Discover Tuesday' from film title
- remove 'toddler time' from film title
- remove 'singalong' from film title

## [2.0.3] - 2014-10-19

### Added
- Better Q&A/panel removal from titles
- deal with various title edge cases
- remove years from titles

## [2.0.2] - 2014-10-19

### Added
- No screenings in York for 'basement events'
- more flexible 2d removal
- better title sanitizations
- deal with ROH Encore
- better spacing on 'event' titles

## [2.0.1] - 2014-10-19

### Added
- Better parsing of ampersands in film titles
- Better parsing of autism screening film titles
- Better parsing of bad spacing in film titles
- Better parsing of Q&A events
- Better parsing of rogue screening types
- Better parsing of free screening types

## [2.0.0] - 2014-10-16

### Added
- Live testing rake task
- Ruby 2.1.3 on Travis

### Changed
- Internal structure of parsers
- Title sanitization
- Broke up monolith of Cinema class
- Fixture update
- Rubocop

### Removed
- Only the badness
