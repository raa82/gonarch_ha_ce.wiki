# What is Gonarch HA?

Gonarch HA is a tool  created in Python3 to implement a full high availability solution for MySQL, all in one. The capabilities you will find here:
* Load balancing
* Traffic routing and splitting based on read or wirte traffic
* Replication manager (auto failover, auto rejoin, node discovery)

The hierarchy in Gonarch is as follows: Workspace > Cluster > Node group > Node

**Workspace**: This represents the Gonarch instance or service that is running on your server. You can have only one per server.

**Cluster**: A cluster of databases that is composed of a primary and one to many replicas. You can have many clusters in one Workspace.

**Node group**: (Not implemented) A logical group of nodes. The idea is to perform actions on this group that will affect all the nodes underneath.

**Node**: The representation of a single database instance.

***

**NOTE**: This tool is currently under development, so take it with curiosity and eagerness for fun, but not for production

# Licensing

Gonarch is released under GNU licensing and everything was developed in house except the load balancing layer that right now is relying on **HAProxy **(Open source too) but it will be replaced by a own built module at some point.
