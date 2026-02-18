[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / shuffle

# Function: shuffle()

> **shuffle**\<`T`\>(`this`, `seed?`): `T`[]

Defined in: [src/Array.extension.ts:584](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L584)

Randomly shuffles the array in place.
Uses an optional seed for deterministic shuffling.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be shuffled |
| `seed?` | `string` | Optional seed value for deterministic shuffling. |

## Returns

`T`[]

The modified array.
