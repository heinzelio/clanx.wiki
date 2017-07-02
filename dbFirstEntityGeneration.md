How to generate entity classes from tables in the database
==========================================================


taken from the [symfony documentation](http://symfony.com/doc/current/doctrine/reverse_engineering.html)

Step 1
------
Create mapping information

    $ php bin/console doctrine:mapping:import --force AppBundle xml

This creates files into ./src/AppBundle/Resources/config/doctrine/

Step 2
------
Generate entity classes with annotation mappings

    $ php bin/console doctrine:mapping:convert annotation ./src
    $ php bin/console doctrine:generate:entities AppBundle
