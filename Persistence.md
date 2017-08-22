Sometimes we want to persist jobs across session. SwiftQueue comes with a default persister. When scheduled, the task will be store in user default. You can also create your own persister.

```swift
SwiftQueueManager(creators: [TweetJobCreator()], persister: UserDefaultsPersister())

// By default, jobs are not persisted.
jobBuilder.persist(required: true)
```

That's it. 