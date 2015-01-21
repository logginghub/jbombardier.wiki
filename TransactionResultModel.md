The transaction result model is a representation of the aggregated values for a single test or transaction.

The view at bottom of the console window is a list of transaction result models.

They summarise the following information:

* Test name
* Transaction name, where relevant
* The SLA, if configured
* The total transaction count
* The target transaction's per second (effectively agents * threads * target rate)
* A 5 second moving average of the total successful transactions per second
* A 5 second moving average of the mean duration of the successful transactions
* The 90th percentile duration of the successful transactions - this is based on a moving window, configured using _maximumResultsPerKey_
* The standard deviation (population - although this doesn't sound like the right choice) of the successful transactions - based on the same moving window of successful results
* The time-in-test - this is a 5 second moving average of the mean duration each test/transaction spent executing _beforeIteration_, _runIteration_ and _afterIteration_. This is useful as it provides the data for the next bit...
* The theoretical maximum success rate (ceiling rate) of the test for a single thread - 1000/time-in-test - effectively gives us the maximum rate you'll be able to drive a single thread through your test. This is very important when it comes to working out your next bottleneck - you'll never be able to fire data at your system faster than this value on a single thread.

