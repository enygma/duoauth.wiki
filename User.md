The **User** object is used to get information (mostly from the "Auth" integration) about the users in your account.

#### Creating a new User

A new *User* can be be made as an instance of the main *User* class:

```php
$user = new \DuoAuth\User();
```

By default, this user will have null values for it's properties. You'll need to fetch the user (by username) if you want to populate it with data. The two following lines do the same thing:

```php
$user->findByUsername('ccornutt');
$user->find(array('username'=>'ccornutt');
```

If the user is found, it populates the object with the data returned from the API.