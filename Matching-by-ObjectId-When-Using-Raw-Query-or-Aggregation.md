## Scenario
You are using the raw query or raw aggregation functionality and you want to match a document by ObjectId.

## Sample Data
Give the sample data below:  

    {
        "_id" : ObjectId("57f79499cd3aa1000a5643b7"),
        "_class" : "ng.supermart.recipes.DModels.Recipe",
        "title" : "Oyelaking's Noodles Special",
        "description" : "My special indomie recipe",
        "durationHrs" : 0,
        "durationMins" : 25,
        "cat" : [ 
            "Main dish", 
            "Breakfast"
        ],
        "tags" : [ 
            "noodles", 
            "short preparation time", 
            "easy to prepare"
        ],
        "user" : {
            "userId" : 10007,
            "userName" : "Dean Marko"
        },
        "enabled" : true,
        "updated_at" : ISODate("2016-10-10T21:29:15.176Z"),
        "created" : ISODate("2016-10-07T12:27:05.906Z"),
        "reviews" : [ 
            {
                "rating" : 4.0,
                "comment" : "This is just excellent, I tell you.",
                "user" : {
                    "userId" : 10007,
                    "userName" : "Dean Marko"
                }
            }, 
            {
                "rating" : 5,
                "comment" : "This is just excellent, I tell you.",
                "user" : {
                    "userId" : 10008,
                    "userName" : "Dean Marko"
                }
            }, 
            {
                "rating" : 5,
                "comment" : "This is just excellent, I tell you.",
                "user" : {
                    "userId" : 10009,
                    "userName" : "Dean Marko"
                }
            }, 
            {
                "rating" : 5,
                "comment" : "This is just excellent, I tell you.",
                "user" : {
                    "userId" : 10010,
                    "userName" : "Dean Marko"
                }
            }
        ],
            "url" : "oyelakings-indomie-special"
        }
  


## MongoDb Query
    db.getCollection('recipes').aggregate([
        {$match : {_id : ObjectId("57f79499cd3aa1000a5643b7")}},
        {$project : {
            "userReview" : {
                $filter : {
                    input : "$reviews",
                    as : "review",
                    cond : { $eq: [ "$$review.user.userId", 10007 ] }
                }
            }
        }},
        {$unwind : "$userReview"}
    ])

## Equivalent Query in Moloquent
You should of course first import the Moloquent ObjectID class  

> use MongoDB\BSON\ObjectID;

Then to query:  

        $response = self::raw(function ($collection) {
                return $collection->aggregate([
                    ['$match' => ["_id" => new ObjectID("57f79499cd3aa1000a5643b7")]],
                    [
                        '$project' => [
                            'userReview' => [
                                '$filter' => [
                                    'input' => '$reviews',
                                    'as' => "review",
                                    'cond' => ['$eq' => ['$$review.user.userId', 1007]]
                                ]
                            ]
                        ]
                    ],
                    ['$unwind' => '$userReview']
                ]);
        });

Writing the above $match pipeline stage as:

    ['$match' => ["_id" => "57f79499cd3aa1000a5643b7"]]  

This will not match the document. Matter of fact, it will not match anything