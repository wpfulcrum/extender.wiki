This submodule provides functionality to make your job easier when working with arrays.  Less code for you is a good thing!

## Dot Notation

Deeply nested arrays can be tedious to work with, as you need to add, remove, and access the different levels.  Dot Notation gives you a simplified approach to filter down to where you need to work with the subject array. 

The syntax is:
    `keyLevel1.keyLevel2.keyLevel3`
    
Notice that each key is separated by a dot (.).  

Let's say you are working with a user's dataset and you need to get this person's twitter handle out of the array.  You would do:  `array_get( $user, 'social.twitter' )`;
    
```
$user = array(
	'user_id'   => 504,
	'name'      => 'Bob Jones',
	'social'    => array(
		'twitter' => '@bobjones',
	),
	'languages' => array(
		'php'        => array(
			'procedural' => true,
			'oop'        => false,
		),
		'javascript' => true,
		'ruby'       => false,
	),
);
```
What gets returned then is `'@bobjones'`;
  
>Credit: Taylor Otwell brought us dot notation in the [Laravel framework](https://laravel.com/).  Using his concept, Fulcrum adapts it to fit WordPress running on PHP 5.4 and up.

## API Functions


[`array_add`](https://github.com/WPFulcrum/Support/wiki/array_add)

[`array_exists`](https://github.com/WPFulcrum/Support/wiki/array_exists)
 
[`array_flatten_into_dots`](https://github.com/WPFulcrum/Support/wiki/array_flatten_into_dots)

[`array_get`](https://github.com/WPFulcrum/Support/wiki/array_get)

[`array_get_except`](https://github.com/WPFulcrum/Support/wiki/array_get_except)

[`array_get_first_element`](https://github.com/WPFulcrum/Support/wiki/array_get_first_element)

[`array_get_last_element`](https://github.com/WPFulcrum/Support/wiki/array_get_last_element)

[`array_get_first_match`](https://github.com/WPFulcrum/Support/wiki/array_get_first_match)

[`array_get_last_match`](https://github.com/WPFulcrum/Support/wiki/array_get_last_match)

[`array_get_only`](https://github.com/WPFulcrum/Support/wiki/array_get_only)

[`array_has`](https://github.com/WPFulcrum/Support/wiki/array_has)

[`array_pluck`](https://github.com/WPFulcrum/Support/wiki/array_pluck)

[`array_prepend`](https://github.com/WPFulcrum/Support/wiki/array_prepend)

[`array_pull`](https://github.com/WPFulcrum/Support/wiki/array_pull)

[`array_remove`](https://github.com/WPFulcrum/Support/wiki/array_remove)

[`array_set`](https://github.com/WPFulcrum/Support/wiki/array_set)

#### Filtering Functions

[`array_esc_attr`](https://github.com/WPFulcrum/Support/wiki/array_esc_attr)

[`array_filter_with_keys`](https://github.com/WPFulcrum/Support/wiki/array_filter_with_keys)

[`array_strip_tags`](https://github.com/WPFulcrum/Support/wiki/array_strip_tags)

[`array_trim`](https://github.com/WPFulcrum/Support/wiki/array_trim)
