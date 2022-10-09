**After a successful login**

## Get my followers
```php
$instagram->user->get_my_followers();
```

## Get other user followers

1. Param : Username

```php
$instagram->user->get_user_followers('hasokeyk');
```

## Unfollow

1. Param : Username

```php
$instagram->user->unfollow('hasokeyk');
```