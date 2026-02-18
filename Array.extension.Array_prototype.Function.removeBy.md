[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / removeBy

# Function: removeBy()

> **removeBy**\<`T`\>(`this`, `predicate`): `T`[]

Defined in: [src/Array.extension.ts:97](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L97)

Removes elements from the array based on a given predicate function.
This modifies the original array by filtering out matching elements.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be filtered |
| `predicate` | (`value`, `index`, `array`) => `boolean` | Function determining which elements to remove. |

## Returns

`T`[]

The modified array with elements removed.
