A **world** is the root object in Harmony. Worlds contain [schema](https://github.com/3mcd/harmony-ecs/wiki/Components#schema), as well as [entities](https://github.com/3mcd/harmony-ecs/wiki/Entities) and their [components](https://github.com/3mcd/harmony-ecs/wiki/Components#native-components).

The Harmony API is primarily a collection functions that accept a world as the first parameter and modify it in some way. Some examples include:

```ts
makeSchema(world, Type)
makeEntity(world, Type)
makeQuery(world, Type)
// etc
```

A world is created with `makeWorld`. This function requires a single parameter which configures the default number of entities in your ECS.


```ts
const world = makeWorld(1_000_000)
```