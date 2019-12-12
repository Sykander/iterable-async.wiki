# Async For Each

[![Try iterable-async on RunKit](https://badge.runkitcdn.com/iterable-async.svg)](https://npm.runkit.com/iterable-async)

## Docblock
```
/**
 * Async For Each
 * Loop over an iterable object asynchronously and resolve when all callbacks are resolved
 * Will loop independently from order when callbacks are async
 * @async
 * @param {Function} callback - callback(currentValue, index, array)
 * @param {Object} [thisArg] - must be iterable
 * @throws {TypeError}
 */
async function asyncForEach(callback, [thisArg]) {...}
```

## Examples

### Without binding the function
```
const { asyncForEach } = require('iterable-async'),
  array = [1, 2, 3];

asyncForEach(async element => {
  await somePromise(element);

  console.log('Resolved element ' + element);
}, array);
```
```
// Resolved element 1
// Resolved element 2
// Resolved element 3
```

### Binding the method
```
const { asyncForEach } = require('iterable-async'),
  array = [1, 2, 3];

array.asyncForEach = asyncForEach;

array.asyncForEach(async element => {
  await somePromise(element);

  console.log('Resolved element ' + element);
});
```
```
// Resolved element 1
// Resolved element 2
// Resolved element 3
```