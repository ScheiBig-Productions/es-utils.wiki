[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / groupBy

# Function: groupBy()

Groups array elements by a specified key or function.
Uses `Object.groupBy` or `Map.groupBy` internally.

## Template

Type of this array

## This

`this` array that should be grouped

## Param

Function extracting a key for grouping elements.

## Param

"Object" or "Map" - describes resulting type. Object by default.

## Call Signature

> **groupBy**\<`T`, `K`\>(`this`, `keySelector`, `returnType?`): `Partial`\<`Record`\<`K`, `T`[]\>\>

Defined in: [src/Array.extension.ts:612](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L612)

Groups array elements by a specified key or function.
Uses `Object.groupBy` internally, providing substitution if unavailable.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |
| `K` *extends* `string` \| `number` \| `symbol` | - |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be grouped |
| `keySelector` | (`item`, `index`) => `K` | Function extracting a key for grouping elements. |
| `returnType?` | `"Object"` | "Object" (optional) - describes resulting type. |

### Returns

`Partial`\<`Record`\<`K`, `T`[]\>\>

An object with keys mapped to arrays of corresponding elements.

## Call Signature

> **groupBy**\<`T`, `K`\>(`this`, `keySelector`, `returnType`): `Map`\<`K`, `T`[]\>

Defined in: [src/Array.extension.ts:628](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L628)

Groups array elements by a specified key or function.
Uses `Map.groupBy` internally, providing substitution if unavailable.

### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |
| `K` *extends* `string` \| `number` \| `symbol` | - |

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be grouped |
| `keySelector` | (`item`, `index`) => `K` | Function extracting a key for grouping elements. |
| `returnType` | `"Map"` | "Map" - describes resulting type. |

### Returns

`Map`\<`K`, `T`[]\>

A map with keys mapped to arrays of corresponding elements.
