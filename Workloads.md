This benchmark allows studying different performance aspects of distributed stream processing systems. For each of these we developed separate workloads, which we describe here.


**COMING SOON**: we will soon publish the deployment scripts for each of the workloads.
<!---
# Latency
Latency is one of the most important performance metrics. We measure latency by subtracting the Kafka timestamp from the input and output events. In order to be able to do this, we attach the input timestamp to the record when parsing the record. Throughout the pipeline, we keep the maximum timestamp when records are aggregated. In the output consumer we then attach the output Kafka timestamp and compute the latency by subtracting them.

When a new pipeline is added to this benchmark suite, it is required to add the input Kafka timestamp to the record with the field name "".


# Throughput
## Peak sustainable throughput

## Peak throughput

# Resilience against bursts



# Scalability


# Fault recovery
## Worker failure


## Master failure

## Job failure
---->
