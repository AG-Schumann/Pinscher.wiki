Welcome to the Pinscher wiki!

**Table of Contents:**
1. Overview
2. Installation
3. Setup of the configuration database


***
## Overview

This section describes the open-source alarm processing software Pinscher (Powerful
INterpreter of Slow Control data to Handle Exceptions in Real-time) that was
developed to work with Doberman 5. Pinscher can process large amounts of slow
control data in real-time inside a reliable framework that aims for 100 % up-time. It
can evaluate three different types of alarms, combine different readings arithmetically
and logically group alarms.




***

## Installation 
Installation guide tested for Ubuntu 18.04 LTS

### MongoDB
1. Follow [the instructions](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) to install and start MongoDB. You might want to change the default port that Mongo listens on to something other than the default 27017.
2. Make users with suitable roles. You'll want a generic account with read/write access for Doberman (and its plugins)

### Kafka
1. [Download](http://kafka.apache.org/quickstart) and start Kafka

### Storm
1. Follow [the instructions](https://storm.apache.org/releases/2.0.0/Setting-up-a-Storm-cluster.html) to set up an Apache Storm 2.0.0 cluster 

### Pinscher
1. Download the pinscher.jar file
2. Submit the topology for the specific experiment: 
`$STORM_PATH/bin/storm jar pinscher.jar <MONGO_URI> <EXPERIMENT_NAME>`

## Setup of the configuration database