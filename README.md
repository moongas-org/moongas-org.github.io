# moongas-org.github.io

Welcome to the **Moongas Organization** GitHub Pages website.

## About

Moongas software isn't quite ready for the general public yet, but it's open source software that intends to give you full control of your music collection, by storing metadata such as Spotify track IDs in YAML files that live alongside your MP3/FLAC files if you have them (if you don't, that's fine, media files are optional in Moongas collections). 

Although expansive, the moongas collection live demo site [moongas.org/mediatunes](https://moongas.org/mediatunes) is merely a demo of how Moongas seeks to enable anyone to self-host and share their music collection (either publicly or on your home network, or both).

The idea is to store not only Spotify track IDs, but also IDs for various other streaming services, as well as MusicBrainz IDs and ISRC numbers. This way you will regain complete control of your music collection and not be chained to a single streaming platform, where algorithms are opaque, where artists are undercompensated, where tracks can disappear overnight, where subscription fees may be increased at any time, where policies can change overnight, retroactively rendering your app in violation of their terms _ex post facto_ over features you built before the policy was enacted...

Local music files are great, but you can't share them without violating copyright laws and listening to them doesn't increase the play counts for the artists you love. Moongas bridges the gap, enabling you to have the best of both worlds—local media and multi-platform streaming playback capability for tracks in a collection in which you retain complete control of your files instead of giving up control to a single streaming platform.

## Moongas Collection Live Demo Site (moongas.org)

- [moongas.org](https://moongas.org)

## Organization repositories

The Moongas organization maintains these [public repositories](https://github.com/moongas-org):

- [moongas-collection-demo](https://github.com/moongas-org/moongas-collection-demo) — Canonical example of a Moongas media collection, containing metadata only and no audio files.
- [moongas-mediascan-go](https://github.com/moongas-org/moongas-mediascan-go) — Provides command-line utilities e.g. to scan media files, extract metadata such as ID3v2 tags, and save to SQLite3 database.
- [moongas-mediascan-python](https://github.com/moongas-org/moongas-mediascan-python) — Python library defining core datatypes and facilities for reading Moongas mediascan databases and YAML metadata files.
- [moongas-mediascripts-python](https://github.com/moongas-org/moongas-mediascripts-python) — Python scripts for working with Moongas media collections, e.g. automatic tagging, cover image download, lyrics download, lrc generation with whisper, YAML validation, copying, merging MP3 ID3 tags with YAML track data, etc.
- [moongas-mediatest-python-pytest](https://github.com/moongas-org/moongas-mediatest-python-pytest) — Pytest component for enforcing rules on moongas media collections.
- [moongas-mediatunes-web-vue](https://github.com/moongas-org/moongas-mediatunes-web-vue) — Frontend Vue media player for moongas media collections, blending offline and streaming playback.
- [moongas-mediatunes-svc-python-blacksheep](https://github.com/moongas-org/moongas-mediatunes-svc-python-blacksheep) — Backend API service (original Python and BlackSheep implementation) for moongas media collections, backend for Moongas mediatunes web application.
- [moongas-mediatunes-svc-java-javalin](https://github.com/moongas-org/moongas-mediatunes-svc-java-javalin) — Backend API service (alternative Java and Javalin implementation) for moongas media collections, backend for Moongas mediatunes web application.
- [moongas-org.github.io](https://github.com/moongas-org/moongas-org.github.io) — Source for this public GitHub Pages website.


## The Philosophy of Moongas

### The goal of Moongas is optimum freedom

Streaming platforms require us to surrender too much freedom.
Loose collections of music files offer maximum freedom, however there are severe disadvantages to being so unstructured, e.g. difficulty finding what you want to listen to, missing or incorrect metadata, missing album art, the list goes on. The philosopher G.F.W. Hegel said _"Freiheit ist die Einsicht in die Notwendigkeit"_, which translates in English to "Freedom is the insight into necessity" (or "Freedom is the recognition of necessity", depending on who you ask). By deliberately and prudently giving up some freedoms, we can secure a great deal of other freedoms that we might otherwise lose. 

Example: Interchangeable parts. By giving up the freedom to manufacture products using nuts and bolt of sizes other than standard sizes like metric or SAE, we gain the freedom of being able to work on any product with only two sets of tools, instead of having to buy tools and extremely specific sizes for each product we want to be able to work on. It means I can let you borrow the metric wrenches I use to work on my Toyota and you can use them to work on your Honda. 

Adhering to a standard keeps us all freer. Therefore standards are a necessity. Moongas intends to become a standard format for local media collections. By adopting the Moongas collection standards, you will gain the freedoms provided by the Moongas suite of media library management tools. You will be able to free yourself from the constraints of isolated local media collections and you will be free from the constraints imposed by individual streaming platforms.

### Moongas is chronological

Moongas collections are meant to be historical archives of popular music culture. One of the original goals of this project was to be able to filter music by time period (example use case: 80s dance party, or the radio stations in the original GTA Vice City game). In traditional music collections, the _year_ tag is usually set to the release year of the particular album-pressing, which is often a compilation or a re-release. This makes year sorting not particularly useful, since you may ask for 1990s music and get Paul McCartney. Moongas solves this by adhering to the following rules:

- Moongas album entries do not correspond to specific pressings or releases but to an album in the abstract sense, therefore qualifiers such as _(Deluxe Edition)_, _(Explicit)_, etc. are stripped from the album name.
    - Specific recordings are listed in track YAML file data
- The year of an album is always set to the original or oldest year (typically the year it was recorded, or the year of the original release)
- Compilation albums are not allowed. This is because Moongas is organized around artists, primarily, and only secondarily around albums. Moongas provides scripts like `move_from_various_artists.py` to decompose compilation albums and move the tracks into appropriate individual artist and album directories.
- `albumartist` tags are required and must match the album directory name (after escaping) and must be consistent throughout an album.
- `artist` tags are required and may differ from `albumartist` on a per-track basis.
- Album directory names are required to contain the year in square brackets
- LPs are preferred to Singles (e.g. the _auto-create track yaml_ script will attempt to create LPs instead of Singles)
- Singles are identified by "(Single)" in the album directory name, e.g. `Daniel (Single) [1973]`
- Try to avoid _greatest hits_ albums because the year on such albums is not the year the songs were released, so they skew the historicity of the collection
