[es-utils - API docs](./Home) / [enum](./enum) / EnumConstructor

# Interface: EnumConstructor()

Defined in: [src/enum.ts:77](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L77)

Callable-Constructor interface for [Enum](./enum.Variable.Enum).

Per callable-class convention, class can be constructed with or without `new` keyword.

> **EnumConstructor**\<`T`\>(...`rawValues`): [`Enum`](./enum.TypeAlias.Enum)\<`T`\>

Defined in: [src/enum.ts:119](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L119)

Creates new `Enum`.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* [`Entries`](./enum.TypeAlias.Entries) | Definition of enum properties, that can be direct (enum.A = "A") or aliased (enum.B = "C"). |

## Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| ...`rawValues` | `T` | A specification of enum properties. Specification can consist of mix of strings, and string pairs; for strings, direct properties are created, while pairs create aliased properties with first element as property name and second as its value. |

## Returns

[`Enum`](./enum.TypeAlias.Enum)\<`T`\>

Created object enum, which has all the specified keys and hidden tag
to represent stored values.

## Example

```ts
const Cars = Enum("Audi", "Peugeot", ["Lexus", "Toyota"])
//    ^? => Enum { Audi: "Audi", Peugeot: "Peugeot", Lexus: "Toyota" }
```

## Constructors

### Constructor

> **new EnumConstructor**\<`T`\>(...`rawValues`): [`Enum`](./enum.TypeAlias.Enum)\<`T`\>

Defined in: [src/enum.ts:98](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L98)

Creates new `Enum`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| ...`rawValues` | `T` | A specification of enum properties. Specification can consist of mix of strings, and string pairs; for strings, direct properties are created, while pairs create aliased properties with first element as property name and second as its value. |

#### Returns

[`Enum`](./enum.TypeAlias.Enum)\<`T`\>

Created object enum, which has all the specified keys and hidden tag
to represent stored values.

#### Example

```ts
const Cars = new Enum("Audi", "Peugeot", ["Lexus", "Toyota"])
//    ^? => Enum { Audi: "Audi", Peugeot: "Peugeot", Lexus: "Toyota" }
```

## Properties

| Property | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="prototype"></a> `prototype` | `object` | `[Object: null prototype]` with only constructor attached | [src/enum.ts:138](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L138) |
| <a id="values"></a> `values` | \<`T`\>(`enumObj`) => readonly `T`\[`number`\] *extends* `V` ? `V` *extends* `string` ? `V` : `V` *extends* readonly \[`_K`, `W`\] ? `W` : `never` : `never`[] | Extracts an inspection array, which holds all values that are assigned to `Enum`s keys. Provided as static method, as to not pollute enum's prototype. **Example** `const supportedCars = Enum.values(Cars) // ^? => ("Audi" | "Peugeot" | "Toyota")[]` | [src/enum.ts:135](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L135) |
