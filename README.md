# Chord DHT with replication and mutual exclusion

Group project in DAT110 at HVL, spring 2025. A peer-to-peer distributed hash table based on the Chord protocol, written in Java with Java RMI for communication between nodes. The project skeleton and the assignment come from the course, and the original assignment text is in [ASSIGNMENT.md](ASSIGNMENT.md).

## What it does

Nodes and file keys are hashed onto the same identifier ring. Each node keeps a finger table so that it can find the node responsible for a key in a few hops, and the ring is kept consistent as nodes join through stabilization (`ChordLookup`, `StabilizationProtocols`).

Files are stored as several replicas on different nodes (`FileManager`). When a replica is updated, the change has to reach all replicas without two clients overwriting each other. This is handled with a distributed mutual exclusion algorithm in `MutualExclusion`. A node that wants to update a file sends a request to every node that holds a replica. The requests are timestamped with Lamport clocks so that competing requests can be ordered. The node only goes ahead when all the others have agreed, and it releases the locks when it is done.

There is also a small Swing GUI for searching for files in the ring and for viewing and updating their content.

## Running the tests

The unit tests start a small ring of nodes and check hashing, keys, finger tables, successor lookup, replica placement and mutual exclusion.

```bash
mvn test
```
