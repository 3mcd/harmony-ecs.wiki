First, install Harmony with your package manager of choice.

```sh
npm i harmony-ecs
```

Then, make a world, and specify the number of entities in that world.

```ts
import { makeWorld } from "harmony-ecs"

const world = makeWorld(1_000_000)
```

Define the types of data an entity might have in your world.

```ts
import { makeSchema, formats } from "harmony-ecs"

const Vector2 = { x: formats.float64, y: formats.float64 }
const Health = makeSchema(world, formats.uint32)
const Gunner = makeSchema(world, { fireRate: formats.float64, lastFire: formats.float64, power: formats.float32 })
const Velocity = makeSchema(world, Vector2)
const Transform = makeSchema(world, { position: Vector2, rotation: formats.float64 })
const Projectile = makeSchema(world, { damage: formats.float64 })
const Allegiance = makeSchema(world, formats.uint32 )
```

Make some entities.

```ts
import { makeEntity } from "harmony-ecs"

const Turret = [Transform, Allegiance, Gunner, Health] as const
const Bullet = [Transform, Allegiance, Projectile, Velocity] as const

makeEntity(world, Turret, [
  // transform
  { position: { x: -10, y: 0 }, rotation: Math.PI * 2 },
  // allegiance
  1,
  // gunner
  { fireRate: 1, lastFire: 0, power: 10 },
  // health
  100,
])
makeEntity(world, Turret, [...])
```

Define some queries.

```ts
import { makeQuery } from "harmony-ecs"

const turrets = makeQuery(world, Turret)
const bullets = makeQuery(world, Bullet)
```

Write some logic!

```ts
import { makeEntity } from "harmony-ecs"

// at an interval, probably
for (let i = 0; i < turrets.length; i++) {
  const [entities, [transform, allegiance, gunner]] = turrets[i]
  for (let j = 0; j < entities.length; j++) {
    const g = gunner[j]
    const a = allegiance[j]
    const now = performance.now()
    if (now - g.lastFire > g.fireRate) {
      g.lastFire = now
      makeEntity(Bullet, [...])
    }
  }
}

for (let i = 0; i < bullets.length; i++) {
  const [bulletEntities, [transform,, projectile, allegiance]] = bullets[i]
  for (let j = 0; j < bulletEntities.length; j++) {
    const t = transform[j]
    for (let k = 0; k < turrets.length; k++) {
      const [turretEntities, [h, g, t, a]] = turrets[k
    }
  }
}
```