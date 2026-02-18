[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / descBy

# Function: descBy()

Sorts the array in descending order based on a given selector function.

## Template

Type of this array

## This

`this` array that should be sorted

## Param

Function returning a value for comparison.

## Call Signature

> **descBy**\<`T`\>(`this`, `selector`): `T`[] \| `undefined`

Defined in: [src/Array.extension.ts:420](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L420)

Sorts the array in descending order based on a given selector function.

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

A new array sorted in descending order.

## Call Signature

> **descBy**\<`T`\>(`this`, `selector`): `T`[] \| `undefined`

Defined in: [src/Array.extension.ts:436](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L436)

Sorts the array in descending order based on a given selector function.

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

A new array sorted in descending order.

## Call Signature

> **descBy**\<`T`\>(`this`, `selector`, `config?`): `T`[] \| `undefined`

Defined in: [src/Array.extension.ts:452](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L452)

Sorts the array in descending order based on a given selector function.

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

A new array sorted in descending order.
