[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / splitBy

# Function: splitBy()

> **splitBy**\<`T`\>(`this`, `limit`, `weight`): \[`T`[], `T`[]\]

Defined in: [src/Array.extension.ts:511](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L511)

Splits the array into two sub-arrays based on a weight function and a limit threshold.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of this array |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `this` | `T`[] | `this` array that should be split |
| `limit` | `number` | Maximum sum of weights for the first group. |
| `weight` | (`value`, `index`, `array`) => `number` | Function returning the weight of an element. |

## Returns

\[`T`[], `T`[]\]

A tuple containing two sub-arrays: `[withinLimit, exceedingLimit]`.
