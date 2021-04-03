Replicants related to music. Ipl-overlay-controls allows for music to be pulled from Last.fm, or typed in manually.
These replicants are changed by the "Music" and "Music settings" dashboard panels.

## nowPlaying

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/nowPlaying.json)

Contains the currently playing song. 
This replicant's value is mirrored from either `lastFmNowPlaying` or `manualNowPlaying`,
depending on the value of `nowPlayingSource`.

## musicShown

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/musicShown.json)

Boolean - Determines whether or not music should be shown on the overlays.

## nowPlayingSource

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/nowPlayingSource.json)

Determines where the the value for the `nowPlaying` replicant is currently obtained from.
Monitoring this value is not necessary for graphics.

Expected values:
* `lastfm`
* `manual`

## lastFmNowPlaying

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/lastFmNowPlaying.json)

Contains the currently playing song, as reported by Last.fm.
It is recommended to use `nowPlaying` instead of this replicant to simplify overlay development.

## lastFmSettings

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/lastFmSettings.json)

Contains the username for the Last.fm user that ipl-overlay-controls will get the currently playing song name from.
Monitoring this value is not necessary for graphics.

## manualNowPlaying

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/manualNowPlaying.json)

Contains the currently playing song, as reported by the user.
It is recommended to use `nowPlaying` instead of this replicant to simplify overlay development.

## Code examples

### nowPlaying

```js
const nowPlaying = nodecg.Replicant('nowPlaying', 'ipl-overlay-controls');

nowPlaying.on('change', newValue => {
    console.log(`A new song has started: ${newValue.artist} - ${newValue.song}`);
});
```