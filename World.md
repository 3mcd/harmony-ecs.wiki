A **world** is the root object in Harmony. Worlds contain [schema](https://github.com/3mcd/harmony-ecs/wiki/Components#schema), as well as [entities](https://github.com/3mcd/harmony-ecs/wiki/Entities) and their [components](https://github.com/3mcd/harmony-ecs/wiki/Components#native-components).

A world is created with `World.make`. This function requires a single parameter which configures the default number of entities in your ECS.


```ts
import { World } from "harmony-ecs"

const world = World.make(1_000_000)
```

The Harmony API is primarily a collection of objects comprised of functions. Most of these functions accept a world as the first parameter and modify it in some way. Some examples include:

```ts
import { Schema, Entity, Query, formats } from "harmony-ecs"

const Position = Schema.make(world, { x: formats.float64, y: formats.float64 })
const Type = [Position] as const
Entity.make(world, Type)
Query.make(world, Type)
// etc
```

