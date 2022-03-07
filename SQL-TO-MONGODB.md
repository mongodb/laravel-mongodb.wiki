## sql
```php
User::query()->groupByRaw('country_code')
             ->select(['country_code'])
             ->selectRaw('count(id) as u_count')
             ->selectRaw('count(if(recharge_count>0,id,null)) as pay_count')
             ->get();
```
## mongodb
```js
db.getCollection("users").aggregate([
    {
        $match: {
            created_at: {
                $gte: new ISODate("2020-03-07T00:00:00"),
                $lte: new ISODate("2023-03-07T23:59:59"),
            }
        }
    },
    {
        $group: {
            _id: "$country_code",
            user_count: {$sum: 1},
            pay_count: {
                $sum: {$cond: {if: {$gte: ["$recharge_count", 0]}, then: 1, else: 0}}
            },
            channel_ids: {$addToSet: "$channel_id"}
        }
    },
    {
        $project: {
            _id: 0,
            country_code: "$_id",
            user_count: 1,
            pay_count: 1,
            channels: {$size: "$channel_ids"}
        }
    }
])
```