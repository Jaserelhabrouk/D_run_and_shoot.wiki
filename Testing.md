In developing our project, we wrote a test function for each functionality which you can find [here](https://github.com/Jaserelhabrouk/D_run_and_shoot/tree/main/test).

In Makefile, we manage to run the test functions first and then the main functions will be compile and run.
A log file will be created on [data](https://github.com/Jaserelhabrouk/D_run_and_shoot/tree/main/data) as you execute `make`. You can see the results of the test files which is passed or failed along with the name of test function in log.txt  file. If a test function fail you will see which assertion is failed. 

*Note*: There are some test functions in [test](https://github.com/Jaserelhabrouk/D_run_and_shoot/tree/main/test) directory which their result are not shown in the log file. For those test function it is the responsibility of the developer to check the visualization part of the game as they will open a SDL window and show the results. Some of these test functions are as follows:

* generate_view_test
* win_game_test
* game_over_test
* print_menu_test
* print_options_test
