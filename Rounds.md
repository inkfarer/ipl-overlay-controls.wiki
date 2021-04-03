Replicants related to rounds.

Rounds contain information about what stages and modes are in play at any given stage in the tournament being played.


## activeRoundId

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/activeRoundId.json)

Contains the ID of the round currently selected as active via the "Break Screen" dashboard panel.

## rounds

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/rounds.json)

Contains properties about all defined rounds, specifically the round's declared name, and an array with the stages and modes being played.
Can be manipulated from the "Rounds" dashboard panel.

## gameWinners

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/gameWinners.json)

An array of numbers. Contains which side has won any given round. Set from the "Current Round" dashboard panel.

Expected values:
* 0 - No win has occurred.
* 1 - Team A has won.
* 2 - Team B has won.

## setWinnersAutomatically

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/setWinnersAutomatically.json)

If true, the dashboard tries to set the value for `gameWinners` automatically when the value of the `teamScores` replicant changes.
For example, if the score changes from 1-1 to 1-2 in favor of Team B, the dashboard assumes that the winner of game 3 was Team B.

This replicant is not required to be checked by graphics.

## Code examples

### activeRoundId & rounds

```js
// declare replicants
const activeRoundId = nodecg.Replicant('activeRoundId', 'ipl-overlay-controls');
const rounds = nodecg.Replicant('rounds', 'ipl-overlay-controls');

// wait for replicants to be ready for use:
// https://www.nodecg.dev/docs/classes/waitForReplicants
NodeCG.waitForReplicants(rounds, activeRoundId).then(() => {
    activeRoundId.on('change', newValue => {
        const activeRoundObject = rounds.value[newValue];
        // do something with the new active round
        handleRoundChange(activeRoundObject);
    });
    // detect when a round has been edited
    rounds.on('change', (newValue, oldValue) => {
        if (!oldValue) {
            return;
        }
        const newRound = newValue[activeRoundId.value];
        const oldRound = oldValue[activeRoundId.value];
        // if the rounds differ, do something
        if (doStageGamesMatch(newRound, oldRound)) {
            handleRoundChange(newRound);
        }
    });
});

function handleRoundChange(round) {
    console.log(`The round has changed. It's name is ${round.meta.name}.`);
    console.log('It contains the following games:');
    for (let i = 0; i < round.games.length; i++) {
        const game = round.games[i];
        console.log(`${i+1}: ${game.mode} on ${game.stage}`);
    }
}

function doStageGamesMatch(elem1, elem2) {
    if (elem1.games.length !== elem2.games.length) return false;

    for (let i = 0; i < elem1.games.length; i++) {
        const elem1Game = elem1.games[i];
        const elem2Game = elem2.games[i];

        if (elem1Game.stage !== elem2Game.stage) return false;
        if (elem1Game.mode !== elem2Game.mode) return false;
    }

    return true;
}
```

### gameWinners

```js
const gameWinners = nodecg.Replicant('gameWinners', 'ipl-overlay-controls');
const scoreboardData = nodecg.Replicant('scoreboardData', 'ipl-overlay-controls');

NodeCG.waitForReplicants(gameWinners, scoreboardData).then(() => {
    gameWinners.on('change', newValue => {
        for (let i = 0; i < newValue.length; i++) {
            const winner = newValue[i];
            let winnerName = '';

            if (winner === 0) {
                // No winner has been declared.
                winnerName = 'Undecided';
            } else if (winner === 1) {
                // The first team has won the game.
                winnerName = scoreboardData.teamAInfo.name;
            } else if (winner === 2) {
                // The second team has won.
                winnerName = scoreboardData.teamBInfo.name;
            }

            handleWinner(i, winnerName);
        }
    });
});

function handleWinner(matchNumber, name) {
    console.log(`The winner of match ${matchNumber + 1} is ${name}.`);
}
```