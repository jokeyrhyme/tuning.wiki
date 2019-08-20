## concurrency

- by default, jobs are executed concurrently
- in order to serialise jobs in relation to each other, you can use the `name` and `needs` fields
- an execution plan is not calculated in advance, rather, the pool of job workers repeatedly take any job that already has its `needs` met, over and over until either all jobs are completed, or the remaining jobs are deadlocked

## serial jobs

- we've already encountered some jobs that are arguably better if no other jobs are running concurrently, e.g:

  - "command" jobs that take over the whole interactive terminal session
  - jobs that need to make multiple requests to rate-limited remote hosts (it is better to have a chance at finishing a single job, rather than split precious calls across multiple concurrent jobs and become unable to finish either)

- ideally these cases could be auto-detected or even hard-coded, but we'll probably end up offering a job field to explicitly request serial execution

  - it wouldn't be wise to overload the `needs` field, as serial jobs may still have dependencies