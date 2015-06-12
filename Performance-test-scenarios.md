TEST CONFIGURATION:
As was agrred during meeting we need two configurations to perform tests on: the weaker and the stronger one.
The weaker one is the one we currently use, it has 1 master and 1 slave. The new machine should have 1 master and 3 slaves.

These tests should measure time in which DB responds to queries in order to check if our solution is viable in Big Data scenarios. The results should be then used to generate graph.

Test scenarios are based on:
http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/impala-optimization.html

Some simple test cases:

TEST 1:
"Keyword test"
We should test how many keywords we can search for: 
    a) start with some small amount (for example 5)
    b) add with each iteration 5 more
The amount given above is example and should be changed if we find out that it's too big/small for test scenario.

TEST 2: 
"Aggregation test"
The aggregation test uses a quary that scans a single table, groups the rows, and calculates the size of each group. Measure the time in which DB returns the results. The test should be performed on UserKeywordUsage.

TEST 3:
"Join test"
Perform a join on few example tables (UserActivity and UserKeyWordUsage?). Measure the time needed by DB to respond to query.