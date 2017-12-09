The `array_flatten()` function flattens a multi-dimensional array into a single level (depth). By default, the entire array, meaning all depths, are flattened.  However, you can specify the number of depths.

Note: The keys are not preserved in the flattened level.

## Syntax

```php
array array_flatten(
   array $subjectArray, 
   int $depth = INF
);