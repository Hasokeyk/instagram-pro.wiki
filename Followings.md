**After a successful login**

## Get My Following
```php
$instagram->user->get_my_following();
```

## Get Other User Following

1. Param : Username

```php
$instagram->user->get_user_following('hasokeyk');
```

## Follow

1. Param : Username

```php
$instagram->user->follow('hasokeyk');
```

## Accept Follow Request

1. Param : Username

```php
$instagram->user->accept_follow_request('hasokeyk');
```