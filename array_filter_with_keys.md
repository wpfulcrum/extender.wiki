The `array_filter_with_keys()` function filters an array by passing each `key => value` part to the given callback.  The callback is responsible for the filtering process.

## Why Not Just Use `array_filter`?

PHP 5.6.0 gave us the ability to pass keys to the function [`array_filter`](http://php.net/manual/en/function.array-filter.php) by specifying the third parameter as `ARRAY_FILTER_USE_BOTH`.  That capability is not available from PHP before version 5.6.0.  

Therefore, our function `array_filter_with_keys()` provides the same functionality for earlier versions of PHP.

## Syntax

```
array array_filter_with_keys( 
     array $subjectArray, 
     callable $filteringCallback
);
```

Where:

`$subjectArray` is the array to work on

`$filteringCallback` is a closure, function, or method that filters the elements

## When to Use

Use this function when you want to filter all of the elements in an array, but a convenience function is not available for the job.  This API provides a series of convenience filters, such as:

- [`array_esc_attr`](https://github.com/WPFulcrum/Support/wiki/array_esc_attr)
- [`array_strip_tags`](https://github.com/WPFulcrum/Support/wiki/array_strip_tags)
- [`array_trim`](https://github.com/WPFulcrum/Support/wiki/array_trim)

But when you need a custom one, use this function when the web server is at less than PHP 5.6.0.

***
[&laquo; Back to Array API](https://github.com/WPFulcrum/Support/wiki/Array-API-Functionality)