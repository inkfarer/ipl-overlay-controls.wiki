On the internet, there are many services that aim to make organizing tournaments easier, by providing an interface for players to sign up and find matches and for administrators to manage brackets and resolve match issues. 

Ipl-overlay-controls can pull team and player data from two of these services - Battlefy and Smash.gg.

## Importing team data

Team data is imported from the "Import tournament data" dashboard panel.

### Battlefy

To import a tournament from Battlefy, grab the tournament's ID from it's URL.

If the tournament's URL is `https://battlefy.com/inkling-performance-labs/low-ink-march-2021/604118ca930f3b4c66eb10fe/info`, 
the tournament ID is `604118ca930f3b4c66eb10fe`.

### Smash.gg

Ensure that the Smash.gg API is properly configured - For information on configuration, refer to the [readme.](https://github.com/inkfarer/ipl-overlay-controls/blob/master/README.md)

To import a tournament from Smash.gg, grab the tournament's slug from it's URL.

If the URL is `https://smash.gg/tournament/the-unnamed-tournament`, the slug is `the-unnamed-tournament`.

The short slug may also be used, if known: If the URL is `https://smash.gg/ut`, the slug is `ut`.

### Custom JSON import

Allows for any JSON file to be imported from the web. The advantage of this is that arbitrary information about the teams may be provided in the JSON by it's creator, such as what weapons the players use. Note that not all JSON will work on all overlays.

View an example JSON tournament file created for IPL [here.](https://github.com/inkfarer/ipl-overlay-controls/blob/master/example-tournament-data.json)

## nextTeams

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/nextTeams.json)

Contains information about the teams that are coming up next in the tournament.

In graphics, this replicant's information is typically displayed when `activeBreakScene` is set to "teams". [Example](https://inkfarer.com/img/lowink2-3.png)

## tournamentData

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/tournamentData.json)

Contains information about the most recently imported tournament. Most commonly, this includes the tournament's participating teams and their players.

Monitoring this replicant is typically not required for graphics.

## Code examples

### nextTeams

```js
const nextTeams = nodecg.Replicant('nextTeams', 'ipl-overlay-controls');

nextTeams.on('change', newValue => {
    console.log('The upcoming teams have changed.');
    handleNextTeam(newValue.teamAInfo);
    handleNextTeam(newValue.teamBInfo);
});

function handleNextTeam(team) {
    console.log(`Team ${team.name}`);

    console.log('Players:');
    for (let i = 0; i < team.players.length; i++) {
        const player = team.players[i];
        console.log(`${i + 1}: ${player.name}`);
    }
}
```