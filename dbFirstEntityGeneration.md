How to generate entity classes from tables in the database
==========================================================

Use the following command to generate the entity class.
    $ php bin/console doctrine:generate:entity

The entity name is `AppBundle:MyTableName`

Have the list of columns at hand. You must enter them manually.

taken from the [symfony documentation](http://symfony.com/doc/current/doctrine.html#generating-getters-and-setters)
