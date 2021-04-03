Casters (Also known as Commentators) are the heart of a quality tournament broadcast. They help viewers understand what is happening in the match and provide an interesting perspective on the decisions made by the players make on a second-by-second basis.

## casters

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/casters.json)

Contains information about the current casters. 
Limited to a maximum of 3 by the dashboard and schema to simplify overlay design, and because our tournaments have never had more than two commentators live at once.

## Code examples

### casters

```js
const casters = nodecg.Replicant('casters');

casters.on('change', (newValue) => {
    Object.keys(newValue).forEach((item) => {
        const newCaster = newValue[item];
        console.log('The casters have been updated:');
        handleCaster(newCaster);
    });
});

function handleCaster(caster) {
    console.log(`${caster.name}: ${caster.twitter} on Twitter, ${caster.pronouns} pronouns.`);
}
```