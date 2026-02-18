[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / indexed

# Function: indexed()

> **indexed**\<`T`\>(`this`): `Iterable`\<\[`number`, `T`\]\>

Defined in: [src/Array.extension.ts:75](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L75)

Returns an iterable of tuples containing the array elements and their
corresponding indices.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be indexed |

## Returns

`Iterable`\<\[`number`, `T`\]\>

An iterable providing `[index, element]` pairs.
