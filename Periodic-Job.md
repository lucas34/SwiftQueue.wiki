```
JobBuilder(taskID: taskID, jobType: SendTweetJob.type)
        .delay(inSecond: 1) // delay before execution
        .deadline(date: deadline) // Will be canceled after a certain date
        .persist(required: true) // See persistence section
        .with(params: "Hello TweetWorld") // Add custom params
        .retry(max: 5) // Number of retires if the job fail
        .periodic(count: Int.max, interval: 5) // Auto repeat job. Wait 5 seconds between each run
        .schedule(queue: queue) // Add to queue