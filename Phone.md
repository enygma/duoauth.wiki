A *Phone* type of [[Device]] represents a phone/smartphone device attached to the account.

**Properties:**

- activated (boolean)
- extension
- name (user provided)
- number
- phone_id (internal ID)
- platform (ex. "Google Android")
- postdelay
- predelay
- sms_passcodes_sent
- type (ex. "Mobile")

** Methods:** 

You can use a *Phone* object to associate it with a user account:

```php
<?php
$phoneId = 'internal-phone-id';
$phone = new \DuoAuth\Device\Phone();
$user = new \DuoAuth\User();
$user->findByUsername('ccornutt');
$phone->associate($user, $phoneId);
?>
```