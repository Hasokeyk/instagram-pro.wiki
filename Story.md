## Get All Story

1. Param : Username

```php
$instagram->medias->get_stories('hasokeyk');
```

## Share Photo Story

1. Param : Image Full Path

```php
$image_path = (__DIR__).'/image.png';
$instagram->medias->share_photo_story($image_path);
```

## Share Video Story

1. Param : Image Full Path

```php
$video_path = (__DIR__).'/video.mp4';
$instagram->medias->share_video_story($video_path);
```

## Get My Story Seen User List

1. Param : Story Media ID

```php
$instagram->medias->get_my_story_seen_list(123456789);
```