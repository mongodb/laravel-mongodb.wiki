In [Raw Expressions](https://github.com/jenssegers/laravel-mongodb#raw-expressions) you can see how you do some raw call (aka native call). But sometimes it's not so explicit. This page add some extra informations by example

Here is a practial exemple : 
I would like to do something like this :

```
db.myongomodel.aggregate([
	{$group:
		{_id: '$referenceField', total: {$sum: "$priceField"}, count: { $sum: 1 }}
	}
])
```

With laravel-mongodb you will need to do something like this

```
$data = MyMongoModel::raw(function($collection)
{
	return $collection->aggregate([
		[
			'$group'    => [
				'_id'   => '$referenceField',
				'total' => [
					'$sum'  => '$priceField'
				],
				'count' => [
					'$sum'  => 1
				]
			]
		]
	]);
});

if (!isset($data['result']))
{
	throw new UnexpectedValueException('Error in the query');
}
$myCollectionOfModel = MyMongoModel::hydrate($data['result']);
```
