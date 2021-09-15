Entities in Harmony are fully defined by their component makeup. They are integers that act as "pointers" to a specific row in an archetype table.

The component makeup of an entity is called its **type**. A type is an array of [schema ids](./components#schema) (integers) that identifies the component signature of an entity. For example, if your program had `Health` (1), `Transform` (4), and `Velocity` (9) schemas, an entity with that exact set of components would have a type of `[1,4,9]`.

## Creating and Destroying Entities

An entity is created using the `makeEntity` function, which requires a world and a type:

```ts
const entity = makeEntity(world, [Health])
```

The variable `entity` in the above example holds an integer value that references a row of components in an archetype table. Component data will automatically be created for the entity using the provided type.

Initial values for component data can be provided using a third argument to `makeEntity`:

```ts
makeEntity(world, [Health], 100)
makeEntity(world, [Position, Velocity], [{ x: 0, y: 0 }, { x: 0, y: 0 }])
```

To destroy an entity, call `destroyEntity` with an entity pointer:

```ts
destroyEntity(entity)
```

## Adding and Removing Components

A component can be assigned to an entity using `set`:

```ts
set(world, entity, Faction, 15)
```

A component can be removed from an entity using `unset`:

```ts
unset(world, entity, Faction)
```

## Common Pitfalls

Changing the components of an entity is conceptually similar to splicing an element out of an array. This can lead to familiar pitfalls while iterating.

Take the following example, where the programmer's intent was to splice every element from an array of numbers:

```ts
const arr = [1, 2, 3]
for (let i = 0; i < arr.length; i++) {
  arr.splice(i, 1)
}
```

Index 1 is skipped after the first iteration, leaving the final state of the array as `[2]`. A simple way to resolve this bug is to move backwards through the array (of course `.pop()` would be more efficient here):

```ts
const arr = [1, 2, 3]
for (let i = arr.length - 1; i >= 0; i--) {
  arr.splice(i, 1)
}
```

This strategy also works when modifying an entity's components inside of a query loop:

```ts
for (let i = 0; i < query.length; i++) {
  const [e] = query[i]
  for (let j = e.length - 1; j >= 0; j--) {
    if (logic) unset(e[j], Faction)
  }
}
```

### Entity Manager

The problem explained above is easy to understand yet requires an unintuitive workaround. Most ECS have some way to defer an update until the next loop to avoid similar problems when adding and removing components. Harmony is no exception, and handles this with **entity managers**.

An entity manager is created using the `makeEntityManager` function:

```ts
const manager = makeEntityManager()
```

Deferred operations (like adding/removing components) may be stored inside of an entity manager, then applied to a world later.

`deferSet` and `deferUnset` will store an add and remove operation in the entity manager, respectively:

```ts
deferSet(manager, entity, Faction)
deferUnset(manager, entity, Faction)
```

Accumulated operations are then applied to a world using `applyDeferredOps`:

```ts
applyDeferredOps(world, manager)
```

You'll generally want to call this function at the beginning (or end) of each game tick. Applied operations are automatically cleared from the entity manager.