# Chord DHT with replication and mutual exclusion

Group project in DAT110 at HVL, spring 2025. A peer-to-peer distributed hash table based on the Chord protocol, using Java RMI. Files are replicated across nodes, and updates to the replicas are coordinated with Lamport clocks and a distributed mutual exclusion algorithm. There is also a simple Swing GUI for working with the files.

The project skeleton and the assignment come from the course. The original assignment text is in [ASSIGNMENT.md](ASSIGNMENT.md).

## Running the tests

```bash
mvn test
```
