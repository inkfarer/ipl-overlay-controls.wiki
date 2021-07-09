Casters (Also known as Commentators) are the heart of a quality tournament broadcast. They help viewers understand what is happening in the match and provide an interesting perspective on the decisions made by the players make on a second-by-second basis.

## casters

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/casters.json)

Contains information about the current casters. 
Limited to a maximum of 3 by the dashboard and schema to simplify overlay design.

## mainShowCasters

*Message* ([more info](https://www.nodecg.dev/docs/concepts-and-terminology#messages))

Informs graphics that they should display caster information. Used when a game is ongoing to show caster info below the scoreboard.

## Radia productions

`ipl-overlay-controls` provides a method of loading commentator information through an instance of the [Radia-Productions API.](https://github.com/IPLSplatoon/Radia-Productions)

To use this feature, configure an API URL and authorization key from the bundle configuration (More info at the [readme](https://github.com/inkfarer/ipl-overlay-controls/blob/master/README.md#install)) and set the ID of the Discord server to import casters from through the "Settings" panel in the `IPL Setup` workspace. After setup is completed, the `Load from VC` button should become available on the `Casters` dashboard panel.

## Code examples

### casters

```js
const casters = nodecg.Replicant('casters');

casters.on('change', (newValue) => {
    console.log('The casters have been updated:');
    Object.keys(newValue).forEach((item) => {
        const newCaster = newValue[item];
        handleCaster(newCaster);
    });
});

function handleCaster(caster) {
    console.log(`${caster.name}: ${caster.twitter} on Twitter, ${caster.pronouns} pronouns.`);
}
```