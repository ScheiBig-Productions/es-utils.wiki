[es-utils - API docs](./Home) / [contract-violation-error](./contract-violation-error) / ContractViolationError

# Interface: ContractViolationError

Defined in: [src/contract-violation-error.ts:22](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/contract-violation-error.ts#L22)

Represents a runtime contract violation - typically thrown when a function
is called in a way that should never happen under correct program logic.

Internally used by `Error.never` and `Object.require`.

## Extends

- `Error`

## Properties

| Property | Type | Description | Overrides | Inherited from | Defined in |
| ------ | ------ | ------ | ------ | ------ | ------ |
| <a id="cause"></a> `cause?` | `string` \| `Error` | Cause of contract violation. This is only customizable part of error, as `message` is pre-set by implementation. | `Error.cause` | - | [src/contract-violation-error.ts:29](https://github.com/ScheiBig-Productions/es-utils/blob/main/src/contract-violation-error.ts#L29) |
| <a id="message"></a> `message` | `string` | - | - | `Error.message` | node\_modules/typescript/lib/lib.es5.d.ts:1077 |
| <a id="name"></a> `name` | `string` | - | - | `Error.name` | node\_modules/typescript/lib/lib.es5.d.ts:1076 |
| <a id="stack"></a> `stack?` | `string` | - | - | `Error.stack` | node\_modules/typescript/lib/lib.es5.d.ts:1078 |
