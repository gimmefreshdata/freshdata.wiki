This page describes a high-level description of the system that runs http://gimmefreshdata.github.io and associated services.

# components
Fresh Data uses the following components:

1. https://github.com/gimmefreshdata/gimmefreshdata.github.io uses [GitHub pages](https://pages.github.com) and [Jekyll](https://jekyllrb.com) to provide web pages at http://gimmefreshdata.github.io 
1. [Archive](http://archive.effechecka.org) uses [Jenkins](http://jenkins-ci.org) to manage occurrence data archives and notifications. 
1. https://github.com/jhpoelen/effechecka uses [Akka](http://akka.io) to run the [[api]] as a service and notify subscribers of new data.
1. the spark job at https://github.com/bio-guoda/idigbio-spark uses [Apache Spark v2.0.1](http://spark.apache.org), [Mesos v0.23](http://mesos.apache.org) and [Kafka v0.9.0.0](http://kafka.apache.org) to crunch the data archives and populate monitors with relevant occurrence data and publish notification. 
1. Both the [[api]] and the [spark job](https://github.com/bio-guoda/idigbio-spark) use [Cassandra v2.1.15](http://cassandra.apache.org) to persist monitors and searches, cache monitor results and store subscriber information.
1. [Mesos v0.23](http://mesos.apache.org) + [Marathon](https://github.com/mesosphere/marathon) to run [[api]], [Apache Spark](http://spark.apache.org), and [Kafka v0.9.0.0](http://kafka.apache.org). Cassandra runs as a service outside of Mesos/Marathon (see https://github.com/gimmefreshdata/freshdata/issues/37).


# dynamics
Roughly three workflows are supported: subscribe, add archive and notify.

## subscribe
A freshdata user specifies search criteria and subscribes to a monitor.  On subscribing to the monitors, the user receives a notification by email or webhook. On requesting a monitor, a [spark job](http://github.com/bio-guoda/idigbio-spark) is launched to collect occurrence records from registered data archives that match the search criteria. Once all results are collected and cached in [Cassandra](http://cassandra.apache.org), the job publishes a notification to [Kafka](http://kafka.apache.org). The continuously running notification listener process defined in https://github.com/jhpoelen/effechecka now notifies subscribers http://mailgun.com (email) or by calling a defined url (webhook).

## add archive 
### var 1 - manually add archive
A data manager/provider adds a new data archive by creating a job at [archive](http://archive.effechecka.org) using a Jenkins pipeline cloned and customized from https://github.com/gimmefreshdata/source-neon . After the new archive has been successfully converted to parquet and linked to the freshdata archive library, the subscriber monitors are updated by http://archive.effechecka.org/job/update%20monitors/ . Subscribers are notified daily of new changes to their (fresh) data monitors by http://archive.effechecka.org/job/notify%20subscribers/ .

### var 2 - refresh archive
A [Jenkins pipeline](http://archive.effechecka.org/job/inaturalist) at http://archive.effechecka.org is configured to periodically download a data archive. After download, the Jenkins pipeline compares the previous version of the archive with the new archive. If a change is detected, the monitors are updated by running a spark job.

## notify
Subscribers are notified daily of new changes to their (fresh) data monitors by running http://archive.effechecka.org/job/notify%20subscribers/ . This jenkins pipeline call the api to send notifications (e.g. email, webhook) to subscribers if new data has been added after specified date.

# deployment

At time of writing (Aug 2016), the components are deployed on a single node cluster containing a 32 Core Ubuntu server with 128 GB memory and ~1.5 TB disk space. 