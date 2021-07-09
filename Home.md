# Introduction

Welcome to OSPBench (Open Stream Processing Benchmark) - a benchmarking suite for distributed stream processing frameworks.

This wiki contains documentation for developers and researchers working on benchmarking and testing distributed stream processing frameworks.

Currently, this project includes four frameworks: [Apache Flink](https://flink.apache.org/), [Apache Kafka Streams](https://kafka.apache.org/documentation/streams/), [Apache Spark](https://spark.apache.org/): [Spark Streaming](https://spark.apache.org/docs/latest/streaming-programming-guide.html) and [Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html).

This suite can be used for benchmarking **[[latency | Workloads|Latency]], [[peak sustainable throughput | Workloads|Peak sustainable throughput]], [[peak throughput | Workloads|Peak throughput]], [[scalability | Workloads|Scalability]] and [[fault tolerance | Workloads|Fault tolerance]]**.


Behavior can be analyzed for different pipeline complexities, data characteristics and configuration settings.  

Some uses of this code base can be for benchmarking:
- common stream operations between frameworks and within frameworks
- differences in bottlenecks between frameworks as pipelines become more complex
- latency of different pipelines and implementations
- throughput
- resilience against data bursts
- scalability and resource efficiency
- fault tolerance under different settings and configurations
- speed of recovery
- aspects of state management: influence on recovery, influence on performance,...
- ...

# Table of contents

Quick navigation:

* [[Benchmark]]
  - [[Data | Benchmark#Data ]]
  - [[Processing Pipelines | Benchmark#Processing Pipelines ]]
  - [[Workloads]]
* [[Architecture | Architecture and deployment#Architecture]]
* [[Local deployment | Architecture and deployment#Local deployment for development]]
* [[Deployment on AWS with DC/OS | Architecture and deployment#Deployment on AWS with DC/OS]]
* [[Metrics]]
* [[Frameworks]]
* [[Data Stream Generator]]
* [[Metrics Exporter]]
* [[Output Consumer]]
* [[Evaluation Suite]]
* [[Results and analysis]]
* [[References, Publications and Talks]]

# Questions or need help?

Do you wish to use this project or extend it? The fastest way to contact me is through:
* LinkedIn: [giselle-van-dongen](https://www.linkedin.com/in/giselle-van-dongen/)
* Email: giselle.vandongen@klarrio.com
