The `array_get_first_element()` function gets the first element's value of the given array.  If the array is empty, then the default value is returned.

## Syntax

```
mixed array_get_first_element( 
     array $subjectArray, 
     [ mixed $defaultValue = null ]
);
```

## Examples

```
$user = array(
	'user_id'   => 504,
	'name'      => 'Bob Jones',
	'social'    => array(
		'twitter' => '@bobjones',
		'website' => 'https://bobjones.com',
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

array_get_first_element( $user );
// Returns: 504
```

***
[&laquo; Back to Array API](https://github.com/WPFulcrum/Support/wiki/Array-API-Functionality)