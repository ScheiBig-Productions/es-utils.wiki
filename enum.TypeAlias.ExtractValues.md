[es-utils - API docs](./Home) / [enum](./enum) / ExtractValues

# Type Alias: ExtractValues\<T\>

> **ExtractValues**\<`T`\> = `T`\[`number`\] *extends* infer V ? `V` *extends* `string` ? `V` : `V` *extends* readonly \[infer \_K, infer W\] ? `W` : `never` : `never`[]

Defined in: [src/enum.ts:25](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/enum.ts#L25)

Extractor that lifts property values from enum definition.

## Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Entries`](./enum.TypeAlias.Entries) |
