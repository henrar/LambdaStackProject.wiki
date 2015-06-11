Some simple test cases:

1. We should test how many keywords we can have before DB/Spark breaks. 
    a) start with some small amount (for example 5)
    b) add with each iteration 5 more1

2. Test how many tweets per given keyword can DB return in a given time-frame. This test should test the performance of database and not touch the spark component. This test should be performed on the most popular keywords in order to get the highest possible amount of tweets (if time is of the essence just select all tweets from DB). Would be great if the results were sorted by DB (in order to force it to make more calculations)

3. "Join test", so to speak. After looking at database diagram I think we can try getting UserCategoryUsage and KeyWordUsage and joining those tables? We should choose the biggest tables we can find in database. 

4. Theoretically, we can try to get around limitation of Twitter API (20 tweets per query) and give Spark more stuff by copying tweets - perhaps we can try to make the amount of tweets bigger to test how spark and/or database handles such huge stream of data.