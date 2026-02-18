[es-utils - API docs](./Home) / [enum](./enum) / Enum

# Type Alias: Enum\<T\>

> **Enum**\<`T`\> = [`ExtractEnum`](./enum.TypeAlias.ExtractEnum)\<`T`\> & `object`

Defined in: [src/enum.ts:68](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L68)

Allows for creation of `Enum`, which provides runtime-level enums, without disgusting
generated mess done by TypeScripts `enum`s.

Created enums are frozen and cannot be modified in any way.
Per convention of pure-representation, enums are constructed on top
of `[Object: null prototype]` broken promise chain, ensuring that beside `constructor`
and inspection symbols, no other additional properties are present,
that are not defined by [T](./#t).

## Type Declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `[Symbol_enumValues]` | [`ExtractValues`](./enum.TypeAlias.ExtractValues)\<`T`\> | [src/enum.ts:69](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L69) |

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* [`Entries`](./enum.TypeAlias.Entries) | Definition of enum properties, that can be direct (`myEnum.A === "A"`) or aliased (`myEnum.B === "C"`). |

## Example

```ts
const Cars = Enum("Audi", "Peugeot", ["Lexus", "Toyota"])
//    ^? => Enum { Audi: "Audi", Peugeot: "Peugeot", Lexus: "Toyota" }

type TCars = Enum.type<typeof Cars>
//   ^? => "Audi" | "Peugeot" | "Toyota"

const supportedCars = Enum.values(Cars)
//    ^? => ("Audi" | "Peugeot" | "Toyota")[]

const foo = (car: TCars) => { / some logic / }
// This is valid
foo(Cars.Audi)
// And this too
foo("Audi")
```
