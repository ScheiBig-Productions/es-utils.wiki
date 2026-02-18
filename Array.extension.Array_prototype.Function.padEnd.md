[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / padEnd

# Function: padEnd()

> **padEnd**\<`T`\>(`this`, `targetLength`, `fillValue`): `T`[]

Defined in: [src/Array.extension.ts:545](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L545)

Pads the array with a given value until it reaches the specified length.
Similar to `String.prototype.padEnd`.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be padded |
| `targetLength` | `number` | Desired final length of the array. |
| `fillValue` | `T` | Value used to pad the array. |

## Returns

`T`[]

A new array with padding applied.
