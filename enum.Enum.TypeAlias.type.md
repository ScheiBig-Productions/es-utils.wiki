[es-utils - API docs](./Home) / [enum](./enum) / [Enum](./enum.Namespace.Enum) / type

# Type Alias: type\<E\>

> **type**\<`E`\> = `E`\[*typeof* `Symbol_enumValues`\]\[`number`\]

Defined in: [src/enum.ts:245](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L245)

Extracts a type, which is an union of values that are assigned to `Enum`s keys.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `E` *extends* [`Enum`](./enum.TypeAlias.Enum)\<`any`\> | `typeof` created `Enum`; objects that looks like these on the outside are not supported. |

## Example

```ts
type Cars = Enum.type<typeof Cars>
//   ^? => "Audi" | "Peugeot" | "Toyota"
```
