# Setup

## Creating Tests

All tests extend the `AutomatedTest` class in the `AutomatedTests.workshop` file. This class contains basic methods for setup, running and cleaning up tests as well as the evaluation methods. To create a new test simply create a new class that extends `AutomatedTest` and setup what should be done in the `Setup` and `Run` methods. You can also optionally override the `Cleanup` method if you need extra things cleaned up, by default this method just removes all dummy bots.

## Running a Test

Tests are initialized in the `GetTestsToRun` method. These will be ran when the host hits their Spectate Lock On key (default left click). To add your own test, simply add a constructor of your test to this array. You must cast it to an `AutomatedTest` by adding `<AutomatedTest>` before the constructor. If you would like to exclude a test you can comment out the line with a `//`. 