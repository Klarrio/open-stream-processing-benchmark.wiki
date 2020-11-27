


# Latency
We measure latency by

Latency is computed by subtracting the Kafka timestamps.

# Throughput
For each second we compute the amount of output messages that were published to Kafka by the framework.


# CPU Utilization

We use cadvisor for scraping CPU metrics of the containers.



# Memory

The JMX exporter scrapes memory metrics of the running JVMs.


# Network

Network metrics of the EC2 instances on which we are running, are exported from CloudWatch.
