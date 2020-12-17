In developing our project, we wrote a test function for each functionality which you can find [here]().

In Makefile, we manage to run the test functions first and then the main functions will be compile and run.
A [log.txt]() file will be created as you compile the program. You can see the results of the test files which is passed or failed along with the name of test function. If a test function fail you will see which assertion is failed. 

*Note*: There are some test functions in [test]() directory which their result are not shown in the log file. For those test function it is the responsibility of the developer to check the visualization part of the game as they will open a SDL window and show the results. Some of these test functions are as follows:

* generate_view_test
* win_game_test
* game_over_test
* print_menu_test
* print_options_test
