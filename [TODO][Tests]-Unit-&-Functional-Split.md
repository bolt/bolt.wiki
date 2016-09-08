Existing tests in `tests/phpunit/unit/` need to be cleanly broken out into "unit" and "functional" tests. 

Currently they are mixed, and many functionally written tests should be converted unit tests. 

Valid purpose functional tests should be migrated to `tests/phpunit/functional/` and either:
  * Stub test class(es) and single PHPUnit method marked "Incomplete"
  * Shiny new unit test(s)
