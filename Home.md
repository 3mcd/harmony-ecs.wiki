Welcome to the harmony-ecs wiki!

Harmony is a small, archetypal ECS focused on performance and compatibility. Harmony aims to be one of the fastest pure-JavaScript ECS implementations with support for multiple component storage types.

## Installation

Install Harmony with your JavaScript package manager of choice.

```sh
npm i harmony-ecs
```

## Getting Started

Let's get started with Harmony by building a small "game" with pseudo-code where two turrets shoot projectiles at each other.

Make a world, and specify the number of entities which might exist in that world.

```ts
import { makeWorld } from "harmony-ecs"

const world = makeWorld(1_000_000)
```

Define the types of data an entity might have in your game.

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
  { position: { x: -10, y: 0 }, rotation: Math.PI * 2 }, // Transform
  1, // Allegiance
  { fireRate: 1, lastFire: 0, power: 10 }, // Gunner 
  100, // Health
])
makeEntity(world, Turret, [...])
```

Define some queries.

```ts
import { makeQuery } from "harmony-ecs"

const turrets = makeQuery(world, Turret)
const bullets = makeQuery(world, Bullet)
```

Write some (incomplete) logic!

```ts
import { makeEntity } from "harmony-ecs"

// fire turrets
for (let i = 0; i < turrets.length; i++) {
  const [entities, [t, a, g]] = turrets[i]
  for (let j = 0; j < entities.length; j++) {
    fire(world, t[j], a[j], g[j])
  }
}

// move projectiles
for (let i = 0; i < bullets.length; i++) {
  const [e, [t, , , v]] = bullets[i]
  for (let j = 0; j < e.length; j++) {
    move(t[j], v[j])
  }
}

// apply bullet damage
for (let i = 0; i < bullets.length; i++) {
  const [be, [bt, ba, bp]] = bullets[i]
  for (let j = 0; j < be.length; j++) {
    // iterate each turret
    for (let k = 0; k < turrets.length; k++) {
      const [te, [tt, ta, , th]] = turrets[k]
      for (let l = 0; l < te.length; l++) {
        // check for un-allied turret-bullet collision
        if (ta[l] !== ba[j] && intersects(tt[l], bt[j])) {
          applyProjectile(world, bp[j], th[l], be[j], te[l])
        }
      }
    }
  }
}
```