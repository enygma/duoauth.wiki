The *Authentication* logs show the authentication actions that have been taken by the users of your account. It returns an array of authentication log events. Only the 1000 earliest events will be returned.

To use, just make an object and call `find`:

```php
<?php
$log = new \DuoAuth\Logs\Authentication();
$results = $log->find();
?>
```

For more information see [this section](https://www.duosecurity.com/docs/adminapi#authentication_logs) on the API documentation.