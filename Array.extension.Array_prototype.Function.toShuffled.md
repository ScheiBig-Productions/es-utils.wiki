[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / toShuffled

# Function: toShuffled()

> **toShuffled**\<`T`\>(`this`, `seed?`): `T`[]

Defined in: [src/Array.extension.ts:118](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L118)

Returns a new shuffled version of the array.
Uses an optional seed for deterministic shuffling.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be shuffled |
| `seed?` | `string` | Optional seed value for deterministic shuffling (**unused**). |

## Returns

`T`[]

A new shuffled array.
