[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_constructor](./Array.extension.Namespace.Array_constructor) / range

# Function: range()

Generates an array of numbers to `end - 1`, from optional `start`,
incrementing by optional `step`.
Similar to Python's `range()` in parametrization.

## Call Signature

> **range**(`end`): `number`[]

Defined in: [src/Array.extension.ts:745](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L745)

Generates an array of numbers from `0` to `end - 1`, similar to Python's `range(end)`.

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `end` | `number` | The exclusive upper bound of the range. |

### Returns

`number`[]

An array containing numbers `[0, 1, 2, ..., end - 1]`.

### Example

```ts
Array.range(5); // [0, 1, 2, 3, 4]
```

## Call Signature

> **range**(`start`, `end`): `number`[]

Defined in: [src/Array.extension.ts:757](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L757)

Generates an array of numbers from `start` to `end - 1`,
similar to Python's `range(start, end)`.

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `start` | `number` | The inclusive lower bound of the range. |
| `end` | `number` | The exclusive upper bound of the range. |

### Returns

`number`[]

An array containing numbers `[start, start+1, ..., end - 1]`.

### Example

```ts
Array.range(2, 5); // [2, 3, 4]
```

## Call Signature

> **range**(`start`, `end`, `step`): `number`[]

Defined in: [src/Array.extension.ts:770](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L770)

Generates an array of numbers from `start` to `end - 1`, incrementing by `step`.
Similar to Python's `range(start, end, step)`.

### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `start` | `number` | The inclusive lower bound of the range. |
| `end` | `number` | The exclusive upper bound of the range. |
| `step` | `number` | The step interval between numbers. Must be positive. |

### Returns

`number`[]

An array containing numbers `[start, start+step, ..., < end]`.

### Example

```ts
Array.range(0, 10, 2); // [0, 2, 4, 6, 8]
```
