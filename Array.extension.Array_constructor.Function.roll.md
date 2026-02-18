[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_constructor](./Array.extension.Namespace.Array_constructor) / roll

# Function: roll()

> **roll**\<`T`\>(...`options`): `T`

Defined in: [src/Array.extension.ts:808](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L808)

Selects a random option based on weighted probabilities.
Simulates rolling a weighted dice.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` | Type of option values |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| ...`options` | \[`T`, `number`\][] | Array of `[option, weight]` pairs. |

## Returns

`T`

A randomly selected option, influenced by the weights.

## Example

```ts
Array.roll(["A", 3], ["B", 1]); // "A" is 3× more likely than "B"
```
