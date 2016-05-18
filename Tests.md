## Running Tests

Run `sbt test` to run tests.
Read more about testing with sbt at [sbt documentation](http://www.scala-sbt.org/0.13/docs/Testing.html).
Tests are automatically started by our [continious integration server](http://23.94.190.226:8080/job/scorex/) when a change is pushed to GitHub.

## Code coverage

To build coverage report run `sbt clean coverage test` and build report for subproject you want like `sbt "project basics" "coverageReport"`.

**TODO link to coverage**

## Writing Tests

Scorex uses [ScalaCheck](https://github.com/rickynils/scalacheck/blob/master/doc/UserGuide.md) framework to write tests. There are generators for a lot of common Scorex classes, use them or write your own. 
All tests should be added to appropriate Suite to run with `sbt test` command.