[es-utils - API docs](./Home) / [enum](./enum) / Enum

# Variable: Enum

> **Enum**: [`EnumConstructor`](./enum.Interface.EnumConstructor)

Defined in: [src/enum.ts:68](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L68)

Allows for creation of `Enum`, which provides runtime-level enums, without disgusting
generated mess done by TypeScripts `enum`s.

Created enums are frozen and cannot be modified in any way.
Per convention of pure-representation, enums are constructed on top
of `[Object: null prototype]` broken promise chain, ensuring that beside `constructor`
and inspection symbols, no other additional properties are present,
that are not defined by T.

## Template

Definition of enum properties, that can be direct (`myEnum.A === "A"`)
or aliased (`myEnum.B === "C"`).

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
