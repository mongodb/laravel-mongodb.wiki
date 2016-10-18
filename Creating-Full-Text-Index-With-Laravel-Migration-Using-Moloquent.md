## Scenario
You want to write a Laravel migration to create full text index for a collection.

## MongoDb Query
This is the mongodb query to create the index using a mongo client.

    db.recipes.createIndex({
	    title: "text",
	    description: "text",
	    category: "text",
	    tags: "text"
        }, 
        {
	    weights: {
                title: 32,
		description: 12,
		category: 8,
		tags: 4
            },
            name: "full_text_search_index"
        });

## How to do it in Moloquent
Generate the Laravel migration([Laravel Migration Documentation](https://laravel.com/docs/5.2/migrations#running-migrations)).

And modify the migration to create index for the collection

    <?php

        use Illuminate\Database\Schema\Blueprint;
        use Illuminate\Database\Migrations\Migration;

        class CreateRecipeFullTextIndex extends Migration
        {
            /**
             * Run the migrations.
             *
             * @return void
             */
            public function up()
            {
                Schema::connection('recipedb')->table('recipes', function (Blueprint $collection) {
                    $collection->index(
                        [
                            "title" => "text",
                            "description" => "text",
                            "category" => "text",
                            "tags" => "text"
                        ],
                        'recipe_full_text',
                        null,
                        [
                            "weights" => [
                                "title" => 32,
                                "description" => 12,
                                "category" => 8,
                                "tags" => 4
                            ],
                            'name' => 'recipe_full_text'
                        ]
                    );
                });
            }

            /**
             * Reverse the migrations.
             *
             * @return void
             */
            public function down()
            {
                Schema::connection('recipedb')->table('recipes', function (Blueprint $collection) {
                    $collection->dropIndex(['recipe_full_text']);
                });
            }
        }

Note that we are using `Schema::connection('recipedb')->table('tableName', function(){});` instead of `Schema::table('tableName', function(){});`. This is because the MongoDb connection is not our default connection