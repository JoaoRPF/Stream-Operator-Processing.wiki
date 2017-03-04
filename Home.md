Welcome to the Stream-Operator-Processing wiki!

Developed in "Distributed Applications Development" subject, this project consisted in creating a stream of operators capable of processing tuples. Each operator is represented by a process and it can be replicated for greater availability. This project supports multiple semantics. Each tuple may be processed exactly once, more than once or at least once. Each operator has to perform some task to the tuples it receives (eg. Filter, Duplicate, Remove, etc...)

The idea behind the operators is quite simple. The main interest of this project is to approach some of the relevant techniques in distributed systems, as replication, coordination between replicas, order maintenance etc...
