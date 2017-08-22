Sometimes we want to persist jobs across session. SwiftQueue comes with a default persister. When scheduled, the task will be store in user default. You can also create your own persister.

```swift
let tweetQueueManager = SwiftQueueManager(creators: [TweetJobCreator()], persister: UserDefaultsPersister())

// By defaults, job are not persisted.
// Set persist flag to true in your builder
jobBuilder.persist(required: true)
```

That's it. 