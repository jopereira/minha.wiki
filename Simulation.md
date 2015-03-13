# Documentation for the parallel simulation

## Overview

Minha is based on an event-based parallel simulation kernel. In short, the simulation runs on multiple loosely synchronized timelines as follows:

 * Events scheduled on the same timeline run sequentially. There is thus no need for synchronization when events on the same timeline read and update simulation state.
 
 * Events scheduled on different timelines closely in simulation time can be run in parallel in multiple processor threads. Events on different timelines should thus not read or update shared state. Even if synchronization is used, inconsistency regarding simulation time could be observed (i.e., the effects of a future event). The critical time interval is the fuzzyness configuration parameter.
 
 * Scheduling events, in any timeline, is a thread-safe and efficient operation (i.e., implemented using non-blocking data structure).
  
The simulation kernel does not use blocking synchronization primitives to enforce the fuzzyness invariant or scheduling events, aiming at scalability with multiple processor cores.

## Configuration
  
Taking advantage of the parallel simulation kernel requires that:

 * Simulation state is partitioned and attached to multiple timelines. In Minha, this is achieved by assigning hosts to timelines.
 
 * Interaction between different partitions is done only by scheduling events. In Minha, this happens in the network model, where sending data to a remote host translates into scheduling an event to a different timeline.
  
The configuration required to obtain the maximum parallel speedup without introducing artificial timing jitter is as follows:
  
 * A larger fuzzyness parameter allows for more parallelism. However, it should be less than the minimum latency when scheduling to a different timeline. In Minha, this means that fuzzyness should be less than the network latency for a small packet.

 * The number of processors must be less than or equal to the number of timelines. Configuring too many processors will make them spin without producing useful work, as they never block.
 
 * The number of processors should be less than or equal than the inherent parallelism in the workload. For instance, in a token ring protocol, only one host is running at any given moment. It is thus useless to use a large number of configured processors.
 
It is also possible to configure multiple hosts on a single timeline. This is useful only when the number of hosts is much larger than the number of available processors.
 
The default configuration is contained in default.simulation.properties. It can be overriden by placing simulation.properties in the classpath. See the default configuration for details on available parameters. The default should be appropriate for settings up to 8 cores and tens of simulated processes.
  
The following results show the speedup attained while simulation 30 to 120 hosts in a Intel i5 laptop (2 cores + HyperThreading) and and AMD Opteron server (24 cores):

![Speedup](speedup.png)

These results show the effectiveness of the parallel kernel for most hardware configurations (i.e. up to 8 cores) and the need for higher parallism in the load (i.e., more hosts) to achieve higher speedups.
  
## Interface
 
The simulation is implemented in package pt.minha.simulation, has no external dependencies, and can be used as a pure event-based simulation without Instrumentation and TimeVirtualization. It is contained in the following classes:
 
 * Event: An abstract class that should be extended to define event code. The code runs atomically at a specific simulated time instant. It can be scheduled to the corresponding Timeline. Event objects can also be re-scheduled (before or after having been executed).
  
 * Timeline: A serial timeline of events. Provides the interface for scheduling events. It is obtained from the Scheduler.
  
 * Scheduler: Runs a set of timelines on a set of processor threads. It controls simulation start and stop.
  
There is also an utility class that implements a queued resource. This is however optional and can be re-implemented as desired to obtain different policies.
