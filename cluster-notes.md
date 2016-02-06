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

