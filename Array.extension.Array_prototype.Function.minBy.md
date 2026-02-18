[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / minBy

# Function: minBy()

Finds the minimum element based on a provided selector function.
Returns `undefined` if the array is empty.

## Template

Type of this array

## This

`this` array that should be searched

## Param

Function returning a value for comparison.

## Call Signature

> **minBy**\<`T`\>(`this`, `selector`): `T` \| `undefined`

Defined in: [src/Array.extension.ts:148](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L148)

Finds the minimum element based on a provided selector function.
Returns `undefined` if the array is empty.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be searched |
| `selector` | (`value`) => `number` | Function returning a numeric value for comparison. |

### Returns

`T` \| `undefined`

The element with the lowest value according to `selector`,
or `undefined` if this array is empty.

## Call Signature

> **minBy**\<`T`\>(`this`, `selector`): `T` \| `undefined`

Defined in: [src/Array.extension.ts:166](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L166)

Finds the minimum element based on a provided selector function.
Returns `undefined` if the array is empty.

This function uses `Date.prototype.valueOf` underneath, but only
if overload contract is not nullified.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be searched |
| `selector` | (`value`) => `Date` | Function returning a chronological value for comparison. |

### Returns

`T` \| `undefined`

The element with the lowest value according to `selector`,
or `undefined` if this array is empty.

## Call Signature

> **minBy**\<`T`\>(`this`, `selector`, `config?`): `T` \| `undefined`

Defined in: [src/Array.extension.ts:185](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L185)

Finds the minimum element based on a provided selector function.
Returns `undefined` if the array is empty.

This function uses `Intl.Collator.prototype.compare` underneath, but only
if overload contract is not nullified.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be searched |
| `selector` | (`value`) => `string` | Function returning a textual value for comparison. |
| `config?` | [`IntlCollatorProps`](./Array.extension.declarations.TypeAlias.IntlCollatorProps) | Configuration for `Intl.Collator` |

### Returns

`T` \| `undefined`

The element with the lowest value according to `selector`,
or `undefined` if this array is empty.
