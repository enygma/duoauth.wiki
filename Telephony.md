The *Telephony* logs show the usage of the telephony credits and the actions performed. It returns a list of telephony log events. Only the 1000 earliest events will be returned.

To use, just make an object and call `find`:

```php
<?php
$log = new \DuoAuth\Logs\Telephony();
$results = $log->find();
?>
```

For more information see [this section](https://www.duosecurity.com/docs/adminapi#telephony_logs) on the API documentation.