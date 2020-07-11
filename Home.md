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

1. Set up an Apache Storm 2.0.0 cluster (https://storm.apache.org/releases/2.0.0/Setting-up-a-Storm-cluster.html)
2. Setup the configuration database for the experiment (to be added)
3. Download the pinscher.jar file
4. Submit the topology for the specific experiment: 
`$STORM_PATH/bin/storm jar pinscher.jar <MONGO_URI> <EXPERIMENT_NAME>`

## Setup of the configuration database