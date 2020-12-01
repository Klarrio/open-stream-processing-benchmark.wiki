# What?

This component generates a data stream that is published to Kafka. The processing job can then ingest this data for further processing.

The original data contains a measurement per minute. In this benchmark we speed the sending of data up and send the data of one minute each second. We replace the timestamp in the message by the current timestamp.


# Data description
At a data volume 0:
- There are 68400 observations in the data
- There are 19 distinct measurement ID + lane ID in the data
- There are 12 distinct measurement ID in the data
- There are 34200 speed observations in the data
- There are 34200 flow observations in the data
- There are no missing or invalid observations

The data can be found in the resources folder of this project.

# Settings

Either one or two streams based on the stage that is executed.
