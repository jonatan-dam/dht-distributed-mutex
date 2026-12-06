# Chord DHT with replication and distributed mutual exclusion

A peer-to-peer distributed hash table based on the **Chord** protocol, built with Java RMI. Files are replicated across nodes, and updates to replicas are coordinated with **Lamport clocks** and a **distributed mutual exclusion** algorithm, so every replica stays consistent. University group project (DAT110 Distributed Systems, HVL, spring 2025).

## What it does
- Consistent hashing of nodes and keys onto an identifier ring, with successor/predecessor lookup (`ChordLookup`) and ring stabilization (`StabilizationProtocols`)
- File replication across nodes (`FileReplicator`, `FileManager`)
- Mutually exclusive replica updates using Lamport logical clocks and a voting/permission algorithm (`MutualExclusion`, `LamportClock`)
- A simple Swing GUI for listing, reading and updating distributed files

## Tech
Java · Java RMI · Maven · JUnit · GitHub Actions

## Running the tests
```bash
mvn test
```

_Project skeleton and assignment by the DAT110 course staff at HVL. The original assignment text is in [ASSIGNMENT.md](ASSIGNMENT.md)._
