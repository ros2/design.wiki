# Topological Discovery and Communication Negotiation

## Problem Space

ROS systems tend to be implemented as a **computational graph**, where there are graph **node**'s connected by **topic**'s and **service**'s. The graph which models the computational nodes with their topics and services can be different from the graph which represents the physical groupings and connections which implement the behavior modeled in the topics and services graph.

For the purposes of this document, the graph which defines the computational nodes and how they are connected using topics and services will be referred to as the **computational graph**. The graph which models processes around nodes and physical layers between nodes will be referred to as the **data layer graph**. A **node** is any addressable participant in the **computational graph**, it does not imply how nodes are organized into system processes, i.e. a node is neither necessarily a single process, nor does it necessarily share a process with other nodes.

To demonstrate the difference between the **computational graph** and the **data layer graph**, consider the following:

- A computational graph has nodes N1, N2, N3, and N4.
- N1 is on machine M1 and in process P1.
- N2 is on machine M1 and in process P1.
- N3 is on machine M1 and in process P2.
- N4 is on machine M2 and in process P3.
- N1, N2, N3, and N4 are all publishing and subscribing to topic T1.
- N1 is publishing to topic T2, while N2, N3, and N4 are subscribing to topic T2.

For the purposes of this example, assume these computational nodes can optionally share processes and be on different machines. How this is accomplished is not relevant to this document, but might be covered in another document.

The above describes how the **computational graph** is organized from a conceptual point of view. The existence of a node, its host machine and host process are products of the graph's execution, which would be done by the user executing each in turn, or by a process management system. The topic publications and subscriptions are defined at runtime by the user code in each of the nodes, though for some use cases the topics might also have to be captured externally and statically.

The above constraints do not at all describe the method by which messages over topics are delivered to various nodes of the graph, this is known as the **data layer graph**. It is the responsibility of some entity, or entities, to use this **computational graph** (and optionally the information about process and machine layout) to decide how the **data layer graph** should be implemented and then execute that implementation.

In the current ROS system, each node reports its address and configuration to a master process which coordinates the graph. The master is responsible for maintaining the graph state and notifying nodes of relevant changes to the graph, e.g. a new publisher of a topic which you subscribe to was created. The nodes will then initiate connections to other nodes where appropriate, so in this sense the nodes are somewhat autonomous. You could argue that ROS should have multiple masters rather than sharing one master amongst multiple machines, or that there should be no master and all of the nodes should be completely autonomous. The point here is that there is no one-size fits all solution, therefore this paper will try to identify ways that these discovery and negotiation steps can be abstracted such that may different implementations may be supported.

## Use Cases

For the proposed solution to this design space, this paper will build up the interfaces in layers, such that for different use cases the process can be gracefully degraded. Therefore, this paper will list the use cases in order of complexity.

### Statically Configured Nodes

The most basic use case is where each node is given a list of declarative instructions on how to connect to the data layer. These instructions would likely come in the form of url's, but would be of the notion "Connect to Topic `<topic>` of type `<msg_type>` via `<protocol>://<address>:<port>/` using `<transport>` and `<serialization>`". A more concrete example might be "Connect to Topic `/foo` of type `pkg/Foo` via `udpm://225.82.79.83:11311/` using `<zmq_pgm>` and `<protobuf>`".

The basic building block that this requires is that nodes provide an API which allows something to instruct the node to establish some connection ("connect_to") and to map publishers and subscribers to a given connection ("map_to"). The program parsing the declarative instructions would just iterate over the instructions, calling this "connect_to" function for each url and then the "map_to" function on each publisher and subscriber.

It should be noted that at this point, this "map_to" call should fail if you ask it to do something which it has not previously set itself up to do, e.g. you ask a node to map a topic and subscriber to a connection for which it has not created a Subscriber instance. This constraint implies the need for a life cycle where any publishers and subscribers are instantiated by the node in one step and then connections are made in another step.

Because the decisions about how to connect to the data layer are static, it also removes the possibility for dynamically creating publishers and subscribers on the fly because no entity will be watching for new publishers/subscribers and dynamically determining and executing data layer connections.

Another point is that when nodes loose connection with each other on the data layer (temporary loss of network), the node implementation which calls "connect_to" would be responsible for issuing a new "connect_to" after the connection dies. This implies there should be away to introspect the node by polling it or by getting notifications about the state of the underlying connections which were created.

### Statically Configured Graph

The next more complicated system is one where each node starts and waits for an outside process to tell it how to make its connections to the data layer. In this scenario a central authority has the static configuration of all node addresses and knows how they should be connected to each other in the data layer. In order to execute this, the central authority needs to be able to call the previously described "connect_to" and "map_to" functions remotely.

This adds the necessity for a node to provide a RPC for the "connect_to" and "map_to" functions.

Like the previous use case, ideally someone should be monitoring the state of the connections, reactivating them if necessary. If the central authority has this responsibility then it should have some way of introspecting the state of these connections. This leads to a need for introspection of graph participants be available externally as well.

The main evolution of required functionality for this system over the previous one is that graph participant's interfaces must be remotely accessible. The ability to remotely access the "connect_to" and "map_to" functions is a requirement, where as the ability to access the node's state remotely is only required when an external process is monitoring the connections that were established.

### A Fork in the Features

This is were the system features matrix forks. There are two glaring limitations of the previous use cases:

- Nodes have no general way to notify the rest of the graph about events, events like:
 - node life cycle state changed
 - heartbeat
 - connection_established/connection_lost
 - mapping_established/mapping_lost
 - etc...
- The list of nodes and their addresses, publishers, subscribers, etc. are statically maintained, which prevents:
 - dynamically computing the data layer connections
 - dynamically adding nodes
 - dynamically adding publishers and subscribers

The first limitation is about having the ability to introspect the changes in the **data layer graph** so that the system can react dynamically to things like dropped connections. The second limitation is about having the ability to dynamically discover and manipulate the layout of the **computational graph** which might in turn change the **data layer graph**.

First this paper will look at how the system can be dynamically configured.

### Dynamically Configured Graph with Static Discovery

One of the issues with the "Statically Configured Graph" system described above is that the topics and/or services each nodes provides or uses must be statically defined, either as part of the configuration for each node, or as part of the centralized authority's configuration. This does not allow for dynamically defined topic subscriptions and publications nor dynamically provided services.

In order to enable these type of flexible or dynamic node configurations, each node must provided an externally accessible function for getting the configuration of itself. This would allow a central authority to periodically check each node for new topic subscriptions or publications and/or new service providers and dynamically change the **data layer graph** layout to reflect these changes.

This also allows for a system where the list of graph participants and their location is known, but the data layer graph is unknown and can be determined at runtime. This would allow a small additional flexibility over a completely statically configured system.

### Statically Configured Graph with Data Layer Events

The other issue with the "Statically Configured Graph" system above is that it cannot easily monitor the state of each of the graph participants and their connections because it would require some form of polling or point to point event systems. In order to better facilitate use cases where graph state would be maintained in a decentralized manner, point to point events should be avoided (at least conceptually), and instead participants in the graph should be able to send messages (events) to the "graph" notifying the rest of the graph participants of changes to their own state, and anything which wants to monitor the state of the graph should be able to maintain a consistent state of the graph by listening to messages sent to the graph by its participants. This assumes that nodes are the authority of their state in the graph.

This begins to outline the need for a graph interface, which allows a user to maintain the state of the graph, get asynchronous notifications of graph changes, and send events to the graph. What the graph interface looks like is discussed in a later section.

With a graph interface anyone, either a graph participant or an observer, can monitor the state of the graph and potentially react to changes in the graph. This allows for scenarios like a long running central authority which can setup the graph initially, and restore any connections when necessary at runtime.

Along with data layer events, comes the notion of liveliness. When a connection is terminated for some reason an event should be sent to the graph, but often the reason for a disconnect will be that one end of the connection has dropped off the graph unexpectedly and therefore an event is unlikely to reach the graph. For this reason, it makes sense to include liveliness into the system when data layer events are added. Liveliness is not required, but could be added to any system which has a notion of the graph interface and is able to send and receive messages to the graph, these messages would be some form of heartbeat.

### Dynamically Configured Graph with Data Layer Events and Static Discovery

This system simply adds the data layer events (connection established/lost, heartbeat, etc...) on top of the "Dynamically Configured Graph with Static Discovery". This system would be able to take a static set of nodes, with addresses, and dynamically detect their configuration, determine an appropriate data layer graph, and execute it. It would also be able to adapt to a change in the configuration of the node and adapt to data layer events, like temporarily lost connections, or connection state introspection.

### Dynamically Configured Graph with Dynamic Discovery

The obvious next step is a system where the participants of the graph and their locations (addresses) are discovered at runtime. This information along with the ability for nodes to dynamically configure their topics and services, allows for a lot of the tools which exist currently in ROS. Being able to add a node to the graph in an ad-hoc manner and then dynamically create publishers and subscribers, allows for dynamic introspection of the graph as well as dynamic development of the graph.

Implementation of this system requires the notion of the graph interface, so that on node creation and termination, the node can send messages to the graph, notifying the rest of the graph of their participation in the graph or their leaving of the graph.

This system does not have the data layer events described in previous systems, though it is likely that once you have a system which is capable of dynamic discovery and dynamic configuration, data layer events will likely also be present.

### Dynamically Configured Graph with Data Layer Events and Dynamic Discovery

This is the most fully featured system covered in this paper, as it combines dynamic configuration of nodes (topics and services), dynamic discovery of nodes, and data layer events.

This system is capable of supporting dynamic insertion and removal of nodes in the graph. Each of those nodes can dynamically change their configurations at will. One or more entities can monitor the state of the nodes and their **computational graph** layout, determine part of or a whole **data layer graph** layout, and execute the **data layer graph** layout. Further more these entities can get event driven notifications of changes to the nodes in the graph, changes to their computational graph connections amongst each other, or changes to their data layer connections.

All of these capabilities together allows for complex systems which are capable of dynamic behavior.

### Summary of Use Cases

+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| System Name                     | Node API    | Remote      | Node Config | Data Layer  | Dynamic     | Requires    |
|                                 |             | Node API    | API         | Events      | Discovery   | Graph API   |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| Statically Configured Nodes     | √           |             |             |             |             |             |
|                                 |             |             |             |             |             |             |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| Statically Configured Graph     | √           | √           |             |             |             |             |
|                                 |             |             |             |             |             |             |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| Dynamically Configured Graph    | √           | √           | √           |             |             |             |
| with Static Discovery           |             |             |             |             |             |             |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| Statically Configured Graph     | √           | √           |             | √           |             | √           |
| with Events                     |             |             |             |             |             |             |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| Dynamically Configured Graph    | √           | √           | √           | √           |             | √           |
| with Events & Static Discovery  |             |             |             |             |             |             |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| Dynamically Configured Graph    | √           | √           | √           |             | √           | √           |
| with Dynamic Discovery          |             |             |             |             |             |             |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+
| Dynamically Configured Graph    | √           | √           | √           | √           | √           | √           |
| with Events & Dynamic Discovery |             |             |             |             |             |             |
+---------------------------------+-------------+-------------+-------------+-------------+-------------+-------------+

## Node Life Cycles

Something that wasn't covered in the previous section of use cases was verifiability of the system. There are different levels of the system that may need to be verified, depending on the use case. In the most flexible and dynamic system, you can imagine the user develops the system using all of the freedom which the dynamic system gives him at development time, but also wanting to ensure that his system is up and connected the way he expects. In a simpler system, like the "Statically Configured Graph" system, you could imagine that a centralized authority would want all nodes up and connected before trying to use the system. In both of these cases, the system needs each participant in the graph to report something about their state.

One option is to provide a Life Cycle to nodes in the graph. Each node would have a set series of states in which it could be, something like starting, establishing configuration, establishing connections, running, error, and stopping. The exact states are not as important as the ability for the system to introspect the life cycle state of all of the nodes.

Combining the life cycle information of the nodes with the state of graph could allow for various levels of system verifiability. It would allow something to ask the question, "Is the system up and running?". Currently in ROS, you run a launch file and hope that all of your nodes start without crashing and make the correct connections, and it is difficult to verify if the thing you designed in the launch file is what you got at launch time.

Life cycle information could be presented to the user as an API, which the user should call at various points in the code to signify transitioning to different states. If users are fine with design their code in a structured component like construct, the system could provide life cycle reporting automatically. Life cycle reporting should not be required by default, otherwise it might discourage or make more difficult debugging and experimentation using scripting languages.

Life cycle state information could be provided by nodes in any above described use case except the "Statically Configured Nodes" system. For systems with a graph interface, the life cycle can sent as graph messages, otherwise a simple remote procedure call interface could be provided.

## Proposed Interfaces

### Node Interface

### Graph Interface

This also serves as a good abstraction point for maintaining a graph state and being able to query the state of the graph. This graph interface would be layered, there would be the graph event layer which would simply be able to take graph messages and send or receive them from the graph. This is basically abstracting the graph serialization and transportation.



















































