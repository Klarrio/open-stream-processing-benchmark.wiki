# Description
This component scrapes the JMX endpoints of the workers of each of the frameworks and publishes these onto a Kafka topic. By default, it scrapes every second. The data that is published onto Kafka is later read by the output consumer component which publishes it onto S3.

It collects the following metrics:

- Heap memory: used and committed
- Off-heap memory: used and committed
- System CPU load, process CPU load and system load average
- GC metrics per memory pool (eden, survivor and old generation):
    - collection time
    - collection count
    - duration of last GC
    - memory before and after last GC

The CPU and load metrics are not used in our evaluation suite since we use the ones on a container level coming from cadvisor.


# Deployment

kafka topic: metric-xxxx
