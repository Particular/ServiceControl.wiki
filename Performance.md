## Hardware spec

Single AWS c3.4xlarge instance (16 vCPU, 30 GB RAM, 160 GB SSD)

## Test description

The test was performed by running on a single AWS VM:
 * A message generator set to generate messages at rate around 300/s (oscillating between 250 and 350)
 * A message processor with audit feature enabled
 * An instrumented ServiceControl instance running in the console mode with following non-default properties
  - `MaximumMessageThroughputPerSecond = 350`. Short tests with larger throughput proved that RavenDB can't cope up with deletes at larger rates.
  - `Raven/MemoryCacheLimitMegabytes = 1000`. Otherwise RavenDB seems to consume all available memory without showing any gains in performance.
  - `ServiceControl/HoursToKeepMessagesBeforeExpiring = 1` (requires code change)

## Round 1

First round of the test was carried out with following settings
 * `ServiceControl/ExpirationProcessTimerInSeconds = 180`
 * `ServiceControl/ExpirationProcessBatchSize = 65000`

The SC was running in this mode for around 36 hours without any signs of growing memory consumption. For the entire duration of the test the the SC process was using around 1.5 GB of memory (1 GB of which can be attributed directly to RavenDB cache). 

During normal processing the SC process was consuming up to 40% of total CPU power of the machine. This is probably because of the way RavenDB handles indexing. Inserting new documents causes constant reindexing so essentially the database in the permanent reindexing mode when processing 300-350 messages/s.

Every 3 minutes the expiry process was kicking in. During the query stage when the expiry job is gathering the list of expired messages there was no observable drop in ingesting performance. In the [attached diagram](https://docs.google.com/a/nservicebus.com/spreadsheets/d/12u1OhP2xTDreHzbmQelsYtzp5NRSWyZ6aJ7n9fnNK-Q/edit?usp=sharing) you can see than between red dots at levels 100 and 200 there is no difference in processing rate. 

During the actual delete phase the insert performance drops to zero. The database seems to be unresponsive for a short period of time, being busy deleting data. Looking at 5 second moving average of ingestion throughput, the unresponsiveness window is 3-4 second wide which means that worst case there are 8-9 seconds of unresponsiveness during each run of the expiry job (5%). During the delete phase the CPU utilization drops to roughly 12%, which means that only two vCPUs (or one physical core) is used.

## Round 2

First round of the test was carried out with following settings
 * `ServiceControl/ExpirationProcessTimerInSeconds = 600`
 * `ServiceControl/ExpirationProcessBatchSize = 200000`

Assumption was that with longer gap between the expiration runs we can lower the pressure on CPU created because of the need of reindexing. 

As shown on [this diagram](https://docs.google.com/a/nservicebus.com/spreadsheets/d/1kNWGuQkkYBSoGg-s0X7G7mtUkT2qID4aIy2T9Bf0qOE/edit?usp=sharing) results in terms of percentage of unresponsive time are *substantially worse* than in the first round. There gaps where no message ingestion is happening are between 1 and 3 minutes wide. Even in the best case it means 10% (as compared to 5% in the first round). Also, for obvious reasons, even if the percentage of downtime was the same, one would favor more frequent shorter gaps to less frequent but longer ones.

There was no observable difference in CPU usage during normal ingestion periods. But as delete gaps were longer, it is expected that the average CPU usage would be slightly lower.

### Conclusions

So far we can say that delays between expiration runs longer than 10 minutes do not provide any benefit in terms of resource usage nor throughput. It is possible that the optimal expiration period it somewhere between 3 and 10 minutes. There is a need to conduct another one or two rounds of experiment with timer values somewhere between 1 and 3 and 3 and 10.