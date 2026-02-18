[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / repeat

# Function: repeat()

> **repeat**\<`T`\>(`this`, `count`): `T`[]

Defined in: [src/Array.extension.ts:566](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L566)

Repeats the array `count` times to create a larger array.
Similar to `String.prototype.repeat`.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be repeated |
| `count` | `number` | Number of times to repeat the array. |

## Returns

`T`[]

A new array repeated `count` times.
