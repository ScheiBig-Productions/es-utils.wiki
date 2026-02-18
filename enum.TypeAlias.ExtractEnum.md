[es-utils - API docs](./Home) / [enum](./enum) / ExtractEnum

# Type Alias: ExtractEnum\<T\>

> **ExtractEnum**\<`T`\> = `{ readonly [K in T[number] as K extends string ? K : K[0]]: K extends string ? K : K[1] }`

Defined in: [src/enum.ts:15](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L15)

Extractor that keeps string pairs and creates string pairs from direct strings in
enum definition.

## Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Entries`](./enum.TypeAlias.Entries) |
