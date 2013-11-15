# Topological Discovery and Communication Negotiation

## Problem Space

ROS systems tend to be implemented as a **computational graph**, where there are graph **node**'s connected by **topic**'s and **service**'s. The graph which models the computational nodes with their topics and services can be different from the graph which represents the physical groupings and connections which implement the behavior modeled in the topics and services graph.

For the purposes of this document, the graph which defines the computational nodes and how they are connected using topics and services will be referred to as the **computational graph**. The graph which models processes around nodes and physical layers between nodes will be referred to as the **data layer graph**. A **node** is any addressable participant in the **computational graph**, it does not imply how nodes are organized into system processes, i.e. a node is necessarily a single process, nor does it necessarily share a process with other nodes.

To demonstrate the difference consider the following:

- A computational graph has nodes N1, N2, N3, and N4.
- N1 is on machine M1 and in process P1.
- N2 is on machine M1 and in process P1.
- N3 is on machine M1 and in process P2.
- N4 is on machine M2 and in process P3.
- N1, N2, N3, and N4 are all publishing and subscribing to topic T1.
- N1 is publishing to topic T2, and N2, N3, and N4 are subscribing to topic T2.

For the purposes of this example, assume these computational nodes can optionally share processes and be on different machines. How this is accomplished is not relevant to this document, but might be covered in another document.

The above describes how the **computational graph** is organized from a conceptual point of view. The existence of a node, its host machine and host process are products of the graph's execution, which would be done by the user executing each in turn, or by a process management system. The topic publications and subscriptions are defined at runtime by the user code in each of the nodes, though for some use cases the topics might also have to be captured externally and statically.

The above constraints do not at all describe the method by which messages over topics are delivered to various nodes of the graph, this is known as the **data layer graph**. It is the responsibility of some entity, or entities, to use this **computational graph** (and optionally the information about process and machine layout) to decide how the **data layer graph** should be implemented and then execute that implementation.

In the current ROS system, each node reports its address and configuration to a master process which coordinates the graph. The master is responsible for maintaining the graph state and notifying nodes of relevant changes to the graph, e.g. a new publisher of a topic which you subscribe to was created. The nodes will then initiate connections to other nodes where appropriate, so in this sense the nodes are somewhat autonomous. You could argue that ROS should have multiple masters rather than sharing one master amongst multiple machines, or that there should be no master and all of the nodes should be completely autonomous. The point here is that there is no one-size fits all solution, therefore this paper will try to identify ways that these discovery and negotiation steps can be abstracted such that may different implementations may be supported.

## Use Cases

For the proposed solution to this design space, this paper will build up the interfaces in layers, such that for different use cases the process can be gracefully degraded. Therefore, this paper will list the use cases in order of complexity.

### Statically Configured Nodes

The most basic use case is where each node is given a list of declarative instructions on how to connect to the data layer. These instructions would likely come in the form of url's, but would be of the notion "Connect to Topic `<topic>` of type `<msg_type>` via `<protocol>://<address>:<port>/` using `<transport>` and `<serialization>`". A more concrete example might be "Connect to Topic `/foo` of type `pkg/Foo` via `udpm://225.82.79.83:11311/` using `<zmq_pgm>` and `<protobuf>`".

The basic building block that this requires is that nodes provide an API which allows something to instruct the node to establish some connection ("connect_to") and to map publishers and subscribers to a given connection ("map_to"). The program parsing the declarative instructions would just iterate over the instructions, calling this "connect_to" function for each url and then the "map_to" function on each publisher and subscriber.

It should be noted that at this point, this "map_to" call should fail if you ask it to do something which it has not previously set itself up to do, e.g. you ask a node to map a topic and subscriber to a connection for which it has not created a Subscriber instance. This constraint demands the need for a life cycle where any publishers and subscribers are instantiated by the node in one step and then connections are made in another step.

Because the decisions about how to connect to the data layer are static, it also removes the possibility for dynamically creating publishers and subscribers on the fly because no entity will be watching for new publishers and subscribers and dynamically determining and executing data layer connections.

Another point is that when nodes loose connection with each other on the data layer (temporary loss of network), the node implementation which calls "connect_to" would be responsible for issuing a new "connect_to" after the connection dies. This implies there should be away to introspect the node and poll or get notifications about the state of the underlying connections which were created.

### Statically Configured Graph

The next more complicated system is one where each node starts and waits for an outside process to tell it how to make its connection. In this scenario a central authority has the static configuration of all node addresses and knows how to connect them to the data layer. In order to execute this, the central authority needs to be able to call the previously described "connect_to" and "map_to" functions remotely.

This adds the necessity for a node to provide a RPC for the "connect_to" and "map_to" functions.

Like the previous use case, ideally someone should be monitoring the state of the connections, reactivating them if necessary. If the central authority has this responsibility then it should have some way of introspecting the state of these connections.

### A Fork in Features

This is were the system features matrix forks. There are two glaring limitations of the previous use cases:

- Nodes have no general way to notify the rest of the graph about events, events like:
 - started/stopped
 - life cycle stage changed
 - heartbeat
 - connection_established
 - connection_lost
 - etc...
- The list of nodes, their addresses, publishers, subscribers, etc. are statically maintained, which prevents:
 - dynamically computing the data layer connections
 - dynamically adding nodes
 - dynamically adding publishers and subscribers

The first limitation is about having the ability to introspect the changes in the **data layer graph** so that the system can react dynamically to changes. The second limitation is about having the ability to dynamically discover and manipulate the layout of the **computational graph** which might in turn change the **data layer graph**.

First this paper will look at adding data layer events.

### Statically Configured Graph with Events


