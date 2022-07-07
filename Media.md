You can use `MediaBehavior` to instruct your entities to have one or more media.

You can map medias using two different strategy already exposed by CakePHP:

- `belongsTo` to set a single media file.
- `belongsToMany` to set multiple media files.

## belongsTo

Suppose you need to add a thumbnail for your `blog_posts` table,
you have to add column referencing media using this code:

```sql
alter table blog_posts 
add column thumbnail_media_id integer unsigned not null;

alter table blog_posts
add constraint fk_blog_posts_thumbnail_media_id
foreign key (thumbnail_media_id) 
references media(id);
```

Open `src/Model/Table/BlogPostsTable.php` file and add the 
following code to map the media:

```php
...
class TableNameTables extends BaseTable {
	...
	public function initialize(array $config) {
		$this->addBehavior('FriendsOfBabba/Core.Media', ['media']));
		$this->belongsTo('Media', [
			'className' => 'FriendsOfBabba/Core.Media',
			'foreignKey' => 'media_id',
			'joinType' => 'LEFT',
			'propertyName' => 'media'
		]);
	}
	...
}
```

Open `src/Model/Entity/BlogPost.php` and add new accessible field:

```php
protected $_accessible = [
  ...
  'media' => true,
  ...
];
```

**Done**!