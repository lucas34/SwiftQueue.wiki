Create a task that will run periodically.

```swift
JobBuilder(jobType: CheckForTweet.type)
        // Wait 10 seconds before first execution
        .delay(inSecond: 10)
        // Number if times you want to repeat the job (can be Int.max)
        // Wait 30 seconds between each run
        .periodic(count: 3, interval: 15)
        .schedule(queue: queue) // Add to queue
```

First execution will happen at least 10 seconds after adding to the queue. 
```
       delay       1st       interval        2nd        interval        3rd
       10 sec      run        15 sec         run         15 sec         run
-----|----------|00000000|---------------|0000000000|---------------|0000000000|X      time
     ^          ^        ^               ^          ^               ^          ^
  Schedule     run      done             run        done           run        finish
```