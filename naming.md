Naming conventions
==================

Views
-----

* Views are always located in the folders `/app/Resources/views/%domain%/`
* CRUD views are named
 * `index.html.twig` --> for the list
 * `show.html.twig` --> for the detail
 * `new.html.twig` --> the form to create a new record
 * `edit.html.twig` --> the form to edit an existing record
* Special views are named `show_something.html.twig` (separate words by underscore).

Controller
----------

* Controllers are always located in the folder `/src/AppBundle/Controller/`
* The file is named like the class: `DomainController.php` or `DomainSpecialityController.php`

Services
--------

* Services are always located in the folder `/src/AppBundle/Service/`
* The file is named like the class": `DomainService.php` or `SpecialityService.php`
* The service is registered in the file `/app/config/services.yml` under the name `app.domain` or `app.speciality`
