Replicants related to Scenes. 

IPL's broadcast graphics are typically built with two pages: "Main" and "Break". The "Break" graphic is further split into "Scenes", each showing different information during the intermission period between matches.


## activeBreakScene

[Schema](https://github.com/inkfarer/ipl-overlay-controls/blob/master/schemas/activeBreakScene.json)

Set from the "Break Screen" dashboard panel.
Determines whether the we should be showing:
* A general intermission screen ("main"),
* A screen containing information about the upcoming teams ("teams"), or
* A screen containing information about the ongoing round, including what stages and modes will be played ("stages").

## Code examples

```js
const activeBreakScene = nodecg.Replicant('activeBreakScene', 'ipl-overlay-controls');

activeBreakScene.on('change', newValue => {
    switch (newValue) {
        case 'main':
            console.log('We are switching to the main scene.');
            break;
        case 'teams':
            console.log('We are showing the teams.');
            break;
        case 'stages':
            console.log('We are now showing the stages in play.');
    }
});
```