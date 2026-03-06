```
//server
// 1.20.1
FluidEvents.source(event => {

    //create new "Infinite Fluid"
    event.create('minecraft:lava')

    //remove already registered "Infinite Fluid"
    event.remove('minecraft:water')
})

//1.21.1
FluidEvents.source(event => {

    const { block, level, blockPos, blockState } = event
    
    if (block.getId() === 'minecraft:lava') {
        event.allow()
    }

    if (block.getId() === 'minecraft:water') {
        event.deny()
    }
})
```