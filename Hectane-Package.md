Using Hectane in a Go application to send emails is extremely easy.

### Setup

1. Import Hectane's [`queue`](https://godoc.org/github.com/hectane/hectane/queue) package:

        import "github.com/hectane/hectane/queue"

2. Create a `queue.Config` instance, specifying the directory where emails should be stored while awaiting delivery:

        cfg := &queue.Config{
            Directory:              '/some/dir/...',
            DisableSSLVerification: true,
        }

   _Note: leaving `DisableSSLVerification` at its default value (`false`) can cause delivery problems since quite a few common SMTP servers are configured incorrectly._

3. Create a `queue.Queue` instance, passing the `queue.Config` from the previous step:

        q, err := queue.NewQueue(cfg)

4. The queue will continue to run until stopped:

        q.Stop()

   _Note: the call to `Stop()` will block until all queues are shut down._