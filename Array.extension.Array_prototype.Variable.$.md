[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / [Array\_prototype](./Array.extension.Namespace.Array_prototype) / $

# Variable: $

> `const` **$**: [`IndexProxy`](./Array.extension.declarations.TypeAlias.IndexProxy)\<`unknown`\> = `[]`

Defined in: [src/Array.extension.ts:669](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/Array.extension.ts#L669)

Provides unsafe indexing of an array with support for negative indices.

Works similarly to `Array.at` in regards to index arithmetics,
but it enforces hard bound checks.

## Important

This property is scaffolding for documentation purposes only - it does not work
in any meaningful way.

## This

`this` array that should be indexed

## See

 - Array.at
 - [IndexedMap.$](./Map.extension.Interface.IndexedMap#_)

## Throws

When index (positive or negative) exceeds elements of array - `RangeError`
