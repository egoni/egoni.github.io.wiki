```php


<?php
 
// data array
$data = array("id" => 1, "name" => "Test");
 
// set content type header
header('Content-Type: application/json');
 
// output json data
echo json_encode($data);
 
?>
```