## Get collection

1. Param : Colection ID

```php
$instagram->medias->get_collection('1');
```

## Creating a new collection

1. Param : New Colection Name
2. Param : Speed add post

```php
$instagram->medias->create_collection('COLECTION_NAME','123456');
```

## Edit a collection

1. Param : Collection ID
2. Param : New collection name

```php
$instagram->medias->edit_collection('1','NEW_COLLECTION_NAME');
```

## Delete a collection

1. Param : Collection ID

```php
$instagram->medias->del_collection('1');
```