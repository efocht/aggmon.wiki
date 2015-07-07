AggMon is a distributed application with 4 types of components running on separate servers. On this page we list the failure cases that need to be covered.

## agg_control crash

Restart of agg_control needs to be done manually

#### Failure impact
* agg_collector, data_store and job_aggs continue to run
* system is not noticing new jobs, therefore no new job_agg instances are created. Impact: major: no aggregated metrics for these jobs are computed. The unaggergated metrics land in the database, but are lacking the job ID tags.
* system is not noticing when jobs are finishing, therefore the corresponding job_agg instances continue to run. Impact: Job tagging is wrong, aggregating wrong metrics. Non-aggregated metrics have wrong JOBID label.

#### Recovery
- load last saved state from disk
- send all known components to "resend_state"
- wait 70s (state resends every 60s)
- start missing components (collectors and data stores)
- reset tags and subscriptions of collectors
- kill job aggregators for jobs that are gone
- ask existing and still valid job_aggs to resubscribe
- create aggregation trigger timers for still valid job_aggs
- start job_aggs for currently running jobs which have no aggregator
- program tagging for running jobs on collectors
- ask data stores to resubscribe
