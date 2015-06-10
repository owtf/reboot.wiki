# Reboot Architecture

## Goals

The OWTF reboot architecture aims for scalability first! It also aims for efficiency and modularity.

It relies on a distributed system composed of a Master and Slaves.
The client connect to the Master via a Web interface, adds their targets and run their plugins.

## Overview

    +---------+ +---------+ +---------+ +---------+
    | Slave 1 | | Slave 2 | | Slave 2 | | Slave N |
    +---------+ +---------+ +---------+ +---------+
        ^           ^           ^           ^
        |           |           |           |
        +-----------+-----------+-----------+
                          |
                          ^
                      +--------+
                      | Master |
                      +--------+
                          ^
                          |
                          ^
                      +--------+
           User >---->| Web UI |
           ----       +--------+

## Definition

### User

The User is the one using OWTF Reboot.

### Task Todo

A Task Todo (TT) consists of an action that was requested by a User.
A TT is sent by the Master to its Slaves.

In details, a TT is a string composed of the following elements:

    +----+-----------+--------+-------------+
    | ID | Timestamp | Target | Plugin Code |
    +----+-----------+--------+-------------+

+ ID is a unique value identifying a TT.
+ Timestamp is the time at which the TT was requested by the User.
+ Target is the target against which the tool should be run.
+ Plugin Code is the code of the plugin which has to be run against the Target.

### Task Done

A Task Done (TD) consists of the result of an action that was requested by a User.
A TD is sent by a Slave to its Master.

In details, a TD is a string composed of the following elements:

    +----+-----------+--------+
    | ID | Timestamp | Result |
    +----+-----------+--------+

+ ID is the unique value received in the TT request.
+ Timestamp is the time at which the TD was completed by the Slave.
+ Result is the result of the Plugin Code that has been run against the Target.

### Master

The Master is the piece of software that sends the Task Todo and receives the Task Done.

### Slave

The Slave is the piece of software that receives the Task Todo and send the Task Done.

# Protocol

## Overview

The expect exchanges between the Master and the Slaves is described below:

1. The Master create a job request that is sent to every Slaves
2. The first Slave that accepts the job acknowledge the Master
3. The Master acknowledges the Slave who took the job
4. When the job is done, the Slave who took the job sends the results to the Master
5. The Master merge the results in its database

## Two Slaves or more took the job

In the case where two or more Slaves took the job, only the Slave that has been acknowledge by the Master will
continue. The other Slaves will wait until a timeout value is reached before dropping the task.

## No Slave took the job

In the case where no Slave took the job, the Master will wait until a timeout value is reached before sending the job
another time.

In the case where no Slave took the job after X attempts (X defined in the configuration), the Master reports the error
to the user and drop the job.