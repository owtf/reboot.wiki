# Reboot Architecture

## Goals

The OWTF reboot architecture aims for scalability first! It also aims for efficiency and modularity.

It relies on a distributed system composed of a Master and Slaves.
The client connect to the Master via a Web interface, adds their targets and run their plugins.

## Overview

    +---------+ +---------+ +---------+ +---------+
    | Slave 1 | | Slave 2 | | Slave 2 | | Slave N |
    +---------+ +---------+ +---------+ +---------+
        |           |           |           |
        |           |           |           |
        +-----------+-----------+-----------+
                          |
                          v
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
A TT is saved into a Queue by the Master.
The Slaves retrieve the TTs from the Queue.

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
A TD is saved into a Queue by the Slave.
A TD is retrieved from the Queue by the Master.

In details, a TD is a string composed of the following elements:

    +----+-----------+--------+
    | ID | Timestamp | Result |
    +----+-----------+--------+

+ ID is the unique value received in the TT request.
+ Timestamp is the time at which the TD was completed by the Slave.
+ Result is the result of the Plugin Code that has been run against the Target.

### Master

The Master is the piece of software that fills the TT Queue and empties the TD Queue.

### Slave

The Slave is the piece of software that empties the TT Queue and fills the TD Queue.

# Protocol

## Overview

The expect exchanges between the Master and the Slaves is described below:

1. The Master create a Task Todo.
2. The Master saves the TT into the TT Queue.
3. The first Slave that accepts the TT acknowledge the Master.
4. The Master acknowledges the Slave who took the TT.
5. When the TT is done, the Slave who took it saves the results into the Task Done Queue.
6. The Master retrieves the TD from the TD Queue.
5. The Master merges the results in its database

## Two Slaves or more took the TT

In the case where two or more Slaves took the TT, only the Slave that has been acknowledge by the Master will
continue. The other Slaves will wait until a timeout value X is reached before dropping the TT (X being defined by the User).

## No Slave took the TT

In the case where no Slave took the TT, the Master will wait until a timeout value Y is reached (Y being defined by the User).

In the case where no Slave took the TT after Z attempts (Z defined by the User), the Master reports the error
to the user and drops the TT.