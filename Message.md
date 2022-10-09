## Send a Message

1. Param : Username
2. Param : Message
3. Param : Message theme number (1 = heart, 2 = gift, 3 = confetti, 4 = fire)

```php
$instagram->user->send_inbox_text('hasokeyk','Hi! I like instagram-pro lib',3);
//OR
$instagram->user->send_inbox_text_heart('hasokeyk','Hi! I like instagram-pro lib');
$instagram->user->send_inbox_text_gift('hasokeyk','Hi! I like instagram-pro lib');
$instagram->user->send_inbox_text_confetti('hasokeyk','Hi! I like instagram-pro lib');
$instagram->user->send_inbox_text_fire('hasokeyk','Hi! I like instagram-pro lib');
```

## Send a Link Message
1. Param : Username
2. Param : Message
3. Param : Message theme number (1 = heart, 2 = gift, 3 = confetti, 4 = fire)

```php
$instagram->user->send_inbox_link('hasokeyk','Hi! I like instagram-pro lib',3);
```

## Send a Story Message
1. Param : Username
2. Param : Story Media ID

```php
$instagram->user->send_inbox_story('hasokeyk',123456789);
```