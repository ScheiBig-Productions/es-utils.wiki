[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / ascBy

# Function: ascBy()

Sorts the array in ascending order based on a given selector function.

## Template

Type of this array

## This

`this` array that should be sorted

## Param

Function returning a value for comparison.

## Call Signature

> **ascBy**\<`T`\>(`this`, `selector`): `T`[] \| `undefined`

Defined in: [src/Array.extension.ts:330](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L330)

Sorts the array in ascending order based on a given selector function.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be sorted |
| `selector` | (`value`) => `number` | Function returning a numeric value for comparison. |

### Returns

`T`[] \| `undefined`

A new array sorted in ascending order.

## Call Signature

> **ascBy**\<`T`\>(`this`, `selector`): `T`[] \| `undefined`

Defined in: [src/Array.extension.ts:346](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L346)

Sorts the array in ascending order based on a given selector function.

This function uses `Date.prototype.valueOf` underneath, but only
if overload contract is not nullified.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be sorted |
| `selector` | (`value`) => `Date` | Function returning a chronological value for comparison. |

### Returns

`T`[] \| `undefined`

A new array sorted in ascending order.

## Call Signature

> **ascBy**\<`T`\>(`this`, `selector`, `config?`): `T`[] \| `undefined`

Defined in: [src/Array.extension.ts:362](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L362)

Sorts the array in ascending order based on a given selector function.

This function uses `Intl.Collator.prototype.compare` underneath, but only
if overload contract is not nullified.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be sorted |
| `selector` | (`value`) => `string` | Function returning a textual value for comparison. |
| `config?` | [`IntlCollatorProps`](./Array.extension.declarations.TypeAlias.IntlCollatorProps) | - |

### Returns

`T`[] \| `undefined`

A new array sorted in ascending order.
