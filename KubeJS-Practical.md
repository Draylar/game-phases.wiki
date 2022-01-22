You can interact with the Game Phase API through KubeJS. How about prefixing player messages based on whether they have unlocked a phase?

```javascript
// kubejs/server_scripts/script.js

// You can interact with the Game Phases API in KubeJS to get information on what Phases the player has.
// This can be used to create unique interactions with other mechanics in your mod-pack!
onEvent('player.chat', event => {
    var hasOne = event.player.hasPhase('one');
    if(hasOne) {
        event.player.tell('You are powerful.')
    }
});
```

Phase status syncs to the client, which means you can also access phase data in client-side KubeJS scripts.