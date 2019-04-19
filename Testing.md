Tests were done using JUnit/Mockito for Unit Testing.

## JUnit/Mockito
Unit tests were implemented by testing various scenarios. Currently there exists a wide range of scenarios checking the functionality of the project service methods, custom authentication filters and project aspects.

## Test Coverage
Test coverage spans most of the application ranging from general to specific tests such as:
* Zuul Aspects.
     * These scenarios check to see if the filters and aspects of Zuul.
* JSon Web Token ( JWT ) Authentication Filter.
     * These scenarios test for proper filter pass through and tests for a custom Zuul header. 
* Proper method execution.
