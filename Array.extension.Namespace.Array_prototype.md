[es-utils - API docs](./Home) / [Array.extension](./Array.extension) / Array\_prototype

# Array\_prototype

Namespace groups all members, that will be installed on `Array.prototype` (array instances).

## Variables

| Variable | Description |
| ------ | ------ |
| [$](./Array.extension.Array_prototype.Variable.$) | Provides unsafe indexing of an array with support for negative indices. |

## Functions

| Function | Description |
| ------ | ------ |
| [ascBy](./Array.extension.Array_prototype.Function.ascBy) | Sorts the array in ascending order based on a given selector function. |
| [descBy](./Array.extension.Array_prototype.Function.descBy) | Sorts the array in descending order based on a given selector function. |
| [groupBy](./Array.extension.Array_prototype.Function.groupBy) | Groups array elements by a specified key or function. Uses `Object.groupBy` or `Map.groupBy` internally. |
| [indexed](./Array.extension.Array_prototype.Function.indexed) | Returns an iterable of tuples containing the array elements and their corresponding indices. |
| [maxBy](./Array.extension.Array_prototype.Function.maxBy) | Finds the maximum element based on a provided selector function. Returns `undefined` if the array is empty. |
| [minBy](./Array.extension.Array_prototype.Function.minBy) | Finds the minimum element based on a provided selector function. Returns `undefined` if the array is empty. |
| [padEnd](./Array.extension.Array_prototype.Function.padEnd) | Pads the array with a given value until it reaches the specified length. Similar to `String.prototype.padEnd`. |
| [removeBy](./Array.extension.Array_prototype.Function.removeBy) | Removes elements from the array based on a given predicate function. This modifies the original array by filtering out matching elements. |
| [repeat](./Array.extension.Array_prototype.Function.repeat) | Repeats the array `count` times to create a larger array. Similar to `String.prototype.repeat`. |
| [shuffle](./Array.extension.Array_prototype.Function.shuffle) | Randomly shuffles the array in place. Uses an optional seed for deterministic shuffling. |
| [splitBy](./Array.extension.Array_prototype.Function.splitBy) | Splits the array into two sub-arrays based on a weight function and a limit threshold. |
| [toShuffled](./Array.extension.Array_prototype.Function.toShuffled) | Returns a new shuffled version of the array. Uses an optional seed for deterministic shuffling. |
