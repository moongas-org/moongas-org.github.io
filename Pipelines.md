# Pipelines

## Existing media files

1. `scan-media-files-to-track-yaml` to associate existing audio.
2. `fpcalc-to-track-yaml` to generate fingerprints.
3. `acoustid` to identify recordings (acoustids) based on fingerprints.
4. `acoustid-musicbrainz-recordings` to retrieve recording details, MBIDs and ISRCs for each acoustid result.
5. `spotify` to search those ISRCs.
