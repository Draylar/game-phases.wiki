*Game Phase* is initialized through KubeJS server scripts. If you run KubeJS once, you will see a script.js file inside /kubejs/server_scripts. All content in this tutorial will take place inside this file.

---

To add a phase, hook into the KubeJS `gamephases.initialize` event. You can call `phase` on the provided event object to register new phases to the game. Methods called on your phase object represent restrictions for the phase - as long as the player does not have the phase unlocked, the content will not be available to them.


```javascript
// kubejs/server_scripts/script.js

console.log("Loading up our custom Game Phases script!");

// Register phases when the game starts using the initialize event.
onEvent('gamephases.initialize', event => {

    // Register a simple phase named 'one'
    event.phase('one');
}
```

Great - you now have a phase, and can grant or revoke it using the `/phase` command. The following block gives an example of how you can customize this phase for an example early phase.
```javascript
console.log("Loading up our custom Game Phases script!");

// Register our phases when Game Phases says so (this is when the server starts up).
onEvent('gamephases.initialize', event => {

    // Phase 1 - players can't find or use Iron until they have obtained stone.
    event.phase('one')
        // No using Iron.
        // These items will have a hidden title and be invisible in REI.
        // If a player manages to stick one in their inventory, it will be unusable in recipes.
        // By default, all items which depend on this item for crafting are also disabled.
        // This means all Iron tools will be disabled by default!
        // If you want to disable this, you can pass 'false' in the item method.
        .item('minecraft:iron_ingot')

        // Use item tags to blacklist a group of items!
        .itemTag('minecraft:iron_ores')

        // Iron Blocks will be disguised as stone! This might be too evil...
        .block('minecraft:iron_block', 'minecraft:stone')

        // Block tags work as well!
        .blockTag('minecraft:iron_ores', 'minecraft:stone')

        // By specifying a dimension, you can prevent a player from teleporting to it until this phase is cleared.
        // In this case, we'll disallow accessing The Nether until the player has passed this phase (access to Iron).
        .dimension('minecraft:the_nether')

        // You can also prevent specific entities from spawning around the player until they have unlocked a phase.
        // Creepers on the first night are nasty!
        .entity('minecraft:creeper')
});

// You can interact with the Game Phases API in KubeJS to get information on what Phases the player has.
// This can be used to create unique interactions with other mechanics in your mod-pack!
onEvent('player.chat', event => {
    var hasOne = event.player.hasPhase('one');
    if(hasOne) {
        event.player.tell('You are powerful.')
    }
});
```