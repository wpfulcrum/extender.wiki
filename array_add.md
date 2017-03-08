The `array_add()` function adds the new element(s) you specify at the specified location (via key) when the element does not already exist.  If successful, the new array is returned; else, the original array is returned.

Syntax:

```
mixed array_add( 
     array $subject_array, 
     string|array $key,
     mixed $value
);
```

Examples:

```
$user = array(
	'user_id'   => 504,
	'name'      => 'Bob Jones',
	'social'    => array(
		'twitter' => '@bobjones',
	),
);

$user = array_add( $user, 'social.website', 'https://bobjones.com' );
$user = array_add( $user, array( 'social', 'website' ), 'https://bobjones.com' );
/**
  array(
   	'user_id'   => 504,
   	'name'      => 'Bob Jones',
   	'social'    => array(
   		'twitter' => '@bobjones',
   		'website' => 'https://bobjones.com',
   	),
   )
*/   
```

***
[&laquo; Back to Array API](https://github.com/WPFulcrum/Support/wiki/Array-API-Functionality)