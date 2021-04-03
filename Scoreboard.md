The scoreboard displays what teams are playing in the ongoing match, and the match's score.

## scoreboardData

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/scoreboardData.json)

Contains the teams to be displayed on the scoreboard, with their ink colors and players.

## teamScores

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/teamScores.json)

Contains the standing of the ongoing match.

## scoreboardShown

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/scoreboardShown.json)

Boolean - Determines whether the scoreboard should be visible or not.

## Code examples

### scoreboardData

```js
const scoreboardData = nodecg.Replicant('scoreboardData', 'ipl-overlay-controls');

scoreboardData.on('change', newValue => {
    console.log('The scoreboard data has been updated.');
    console.log(`The flavor text is now set to "${newValue.flavorText}".`);
    if (newValue.swapColorOrder) {
        console.log('The dashboard has indicated that the colors should be swapped.');
    }
    console.log(`The first team is ${newValue.teamAInfo.name}.`);
    console.log(`Their color is ${newValue.swapColorOrder ? newValue.colorInfo.clrB : newValue.colorInfo.clrA}.`);
    console.log(`The second team is ${newValue.teamBInfo.name}.`);
    console.log(`Their color is ${newValue.swapColorOrder ? newValue.colorInfo.clrA : newValue.colorInfo.clrB}.`);
});
```

### teamScores

```js
const teamScores = nodecg.Replicant('teamScores', 'ipl-overlay-controls');

teamScores.on('change', newValue => {
    console.log(`The current match's standings have changed. The score is now ${newValue.teamA}:${newValue.teamB}.`);
});
```