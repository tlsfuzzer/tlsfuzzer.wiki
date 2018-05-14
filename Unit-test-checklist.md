When introducing new features, they need to be testable and tested. Consult the below list for a set of generic requirements.

1. unit test is fast (should execute in few ms)
   * `unittest` module can be used for slow tests or integration tests, but they need to be executed only if special conditions are met, like [environment variables are set](https://stackoverflow.com/a/30310811/462370)
1. is testing only one class
   * use [`mock`](https://docs.python.org/3/library/unittest.mock.html) or stubs if necessary
1. is testing only one method at a time
   * if it's necessary to perform multiple calls to test a given method, all the previous calls need to have standalone test cases
1. test follows the pattern of set → execute → verify → tear down (a.k.a. Arrange, Act, Assert)
1. test should avoid multiple asserts on the same object
   * failing test should not require debugging to point the precise location of the problem
1. variable and method names are explicit
   * use compound names like `input_value_not_None` or `expected_foo` that describe the scenario, conditions and expected result
1. test cases are easy to read by humans
   * tests are part of documentation, they need to be readable to people
1. there is no control flow in the test case
   * test case should not include `if` or `for` statements
1. test does not require access to disk or network resources
   * this makes unit test fragile and much slower (see first point)
1. test checks for side effects, limit values and None
   * interesting parameter values and combinations of parameters are tested
1. test is concrete – does not depend on current time or host configuration
1. both positive and negative tests are present – usual and error code paths are covered (see coverage.io report for the PR)
1. data ordering tests
   * for inputs that take lists of values, check if the system behaves correctly with ordered and unordered lists
1. all tests for a given class are kept in a single test class
1. tests avoid code duplication
1. tests that document broken behaviour are marked with an [`@expectedFailure`](https://docs.python.org/3/library/unittest.html#unittest.expectedFailure) decorator, **not** commented out or removed