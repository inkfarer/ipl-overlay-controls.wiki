Ipl-overlay-controls provides an interface to enter the expected start time and date for the next round, to keep viewers in the loop about the stream's status. It can be set from the "Break Screen" dashboard panel.

## nextRoundStartTime

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/nextRoundStartTime.json)

Contains the minute, hour, day and month of the next round's expected start.

Recently, [Luxon](https://moment.github.io/luxon/) has been used to parse this object and to create an usable date object from it, from which you can determine the time remaining until the round starts.

## nextRoundStartTimeShown

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/nextRoundStartTimeShown.json)

Boolean - Determines whether the next round's start time should be visible.

## Code examples

### nextRoundStartTime

```js
const nextRoundStartTime = nodecg.Replicant('nextRoundStartTime', 'ipl-overlay-controls');

nextRoundStartTime.on('change', newValue => {
    console.log(`The next round is now estimated to start at ${newValue.hour}:${newValue.minute} on ${newValue.day}/${newValue.month}.`);
});
```

### nextRoundStartTime (Using Luxon)

```js
const nextRoundStartTime = nodecg.Replicant('nextRoundStartTime', 'ipl-overlay-controls');
let nextRoundTime;

nextRoundStartTime.on('change', newValue => {
    nextRoundTime = luxon.DateTime.fromObject(newValue);
});

let lastDiff;
setInterval(() => {
    const diff = Math.ceil(nextRoundTime.diffNow(['minutes']).toObject().minutes);
    if (lastDiff !== diff) {
        lastDiff = diff;
        if (diff < 1) {
            console.log('The next round is estimated to start in the past...');
        } else {
            console.log(`The next round is estimated to start in ${diff} minute(s)...`);
        }
    }
}, 1000);
```