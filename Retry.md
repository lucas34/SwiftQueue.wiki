onRetry(error: Error) will be called only if retryCount > 0. By default there is no retry. You can check for the error and decide.

* RetryConstraint.retry Still want to retry
* RetryConstraint.cancel No reason to actually retry
* RetryConstraint.exponential(initial: 1) Exponential backoff