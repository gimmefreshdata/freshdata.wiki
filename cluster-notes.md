Freshdata consists of many parts, many of which have to process a huge amount of information, have to run continuously or are scheduled processes. In order to efficiently run this while keeping the option open to "easily" add servers to increase capacity, a clustered solution is considered. This page contains notes on experiments on setting up an infrastructure that can run freshdata programs.

## Mesos / Marathon / Chronos
https://open.mesosphere.com/getting-started/install/

mesosphere packages mesos (task distributor), chronos (for batch tasks like periodic maintenance) and marathon (for always on tasks like webserver) into a single package called "mesophere". When running on ubuntu 14.04, installing the packages becomes something like ```sudo apt-get mesosphere``` after adding the mesosphere package repositories.

services can be started using commands like ```sudo service marathon restart```, same for chronos, mesos-master and mesos-slave.

in my case, marathon wasn't happy because port 8080 was already used. turns out that creating a file ```http_port``` in ```/etc/marathon/conf``` with value [8082] or any available port, made marathon to bind to the said port. Same strategy can be used to set ```zk``` (zookeeper, a distributed configuration tool/registry) to something like ```zk://apihack-c18.idigbio.org:2181/marathon```

see http://wjb-tech.blogspot.com/2015/03/marathon-mesos-zookeeper-docker-oh-my.html .

### mesos debugging
Mesos creates a sandbox per task it runs. These sandboxes are created at ```/tmp/mesos/slaves/``` by default. This contains directories and stderr for tasks.

## spark on mesos
Spark and Mesos were developed in the same lab (AMPLab at Berkeley) and are now both top-level apache projects. Mesos came first, and Spark started out as an example to show off Mesos ability to distribute tasks across a cluster of machines. In order to submit a spark job to a mesos cluster, a spark mesos cluster dispatcher can be started in marathon. This is a service that accepts spark jobs, and then handles the communication and execution using mesos. Here's some documentation on making this work http://spark.apache.org/docs/latest/running-on-mesos.html .

In our setup we used the following marathon deployment configuration:

```json
{ "id" : "spark-mesos-cluster-dispatcher",
  "cmd" : "cd spark-1.6.0-bin-hadoop2.6 && chmod u+x bin/spark-class && bin/spark-class org.apache.spark.deploy.mesos.MesosClusterDispatcher --master mesos://127.0.1.1:5050",
  "cpus": 1,
  "mem": 1024.0,
  "instances": 1,
  "uris" : ["http://d3kbcqa49mib13.cloudfront.net/spark-1.6.0-bin-hadoop2.6.tgz"],
  "healthChecks": [ 
      {
        "path": "/",
        "port": 8081,
        "protocol": "HTTP",
        "gracePeriodSeconds": 300,
        "intervalSeconds": 60,
        "timeoutSeconds": 20,
        "maxConsecutiveFailures": 3
      }
    ]
}
```

## submitting and killing jobs

Here's an example of using spark-submit to schedule a job on a mesos cluster:
```
# Submit a spark job against a Mesos-Spark configuration.
# see http://spark.apache.org/docs/latest/running-on-mesos.html
#
# SPARK_HOME: where apache has been installed
#


$SPARK_HOME/bin/spark-submit \
--master mesos://[mesos spark dispatch host]:7077 \
--deploy-mode cluster \
--supervise \
--executor-memory 40G \
--driver-memory 6G \
--total-executor-cores 10 \
--class DarwinCoreToParquet \
[some jar] \
[command line arguments] \
```

The dispatcher returns something like:
```json
16/02/25 09:36:44 INFO RestSubmissionClient: Submitting a request to launch an application in mesos://apihack-c18.idigbio.org:7077.
16/02/25 09:36:46 INFO RestSubmissionClient: Submission successfully created as driver-20160225123646-0023. Polling submission state...
16/02/25 09:36:46 INFO RestSubmissionClient: Submitting a request for the status of submission driver-20160225123646-0023 in mesos://apihack-c18.idigbio.org:7077.
16/02/25 09:36:46 INFO RestSubmissionClient: State of driver driver-20160225123646-0023 is now QUEUED.
16/02/25 09:36:46 INFO RestSubmissionClient: Server responded with CreateSubmissionResponse:
{
  "action" : "CreateSubmissionResponse",
  "serverSparkVersion" : "1.6.0",
  "submissionId" : "driver-20160225123646-0023",
  "success" : true
}
```

To kill a job, spark-submit can also be used with something like:

```
$SPARK_HOME/bin/spark-submit --kill driver-20160225123646-0023 --master mesos://[spark mesos dispatcher]:7077
```

an output can be observed like:

```
16/02/25 09:51:38 INFO RestSubmissionClient: Submitting a request to kill submission driver-20160225123646-0023 in mesos://apihack-c18.idigbio.org:7077.
16/02/25 09:51:40 INFO RestSubmissionClient: Server responded with KillSubmissionResponse:
{
  "action" : "KillSubmissionResponse",
  "message" : "Killing running driver",
  "serverSparkVersion" : "1.6.0",
  "submissionId" : "driver-20160225123646-0023",
  "success" : true
}
```

## setting open files limits
Software like cassandra and spark require a bunch of open files to do their work properly. Both suggest to increase ulimit -n (the maximum allowed number of open file) from standard values like 1024 or 8192 to values like 100000. Confusingly, but probably for good reason, these settings for **services** are not managed in ```/etc/security/limits.conf```, but have to be specified explicitly when starting a service as part of the startup script. For mesos, these configurations are managed in places like ```/etc/default/mesos``` (both slave/master), ```/etc/default/mesos-slave``` and ```/etc/default/mesos-master```. Overriding defaults occurs in ```etc/mesos-slave/[property name]``` where the content of the file is the value of the property. Since all processes started by mesos inherit these limits, setting the limits for the mesos services will propagate to the processes started by mesos. 

In short, if you are using spark/cassandra on mesos and you are getting error messages like "too many open file", edit the file ```/etc/default/mesos``` and increase the value in line ```ULIMIT="-n 8192"``` (default that I saw on my system), to something like ```ULIMIT="-n 100000"```. To apply the changes, restart the service using something like ```service mesos-slave restart```. After this, restart the executors through marathon. For some reason, mesos is smart enough to keep executors that run things like cassandra alive even with a restart. The side-effect of this is that the executors still have the previous ulimit settings until they are restarted also.

You can check the applied configuration by using ```cat /proc/[pid]/limits```. 
