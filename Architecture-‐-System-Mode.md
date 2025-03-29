# Architecture - System Model

A distributed system operates within a defined framework of assumptions regarding its environment and operational constraints. These assumptions, collectively forming the **system model**, dictate how the system's components interact, fail, and recover. A well-defined system model allows for the design of algorithms that are robust and adaptable to different execution conditions.

> "A robust system model is one that makes the weakest assumptions: any algorithm written for such a system is very tolerant of different environments, since it makes very few and very weak assumptions."

## Nodes in Our System Model

Creek nodes operate by executing deterministic algorithms. This means that:
- Each node's local computation is entirely dependent on the input message received and its local state at the time of reception.
- The local state after computation is a direct and predictable consequence of the prior state and the received message.
- Any messages sent by a node are deterministically determined by this computational process.

We assume a **crash-recovery failure model**, wherein:
- Nodes can fail only by **crashing** (i.e., they cease execution abruptly due to an error or system failure).
- After a crash, nodes may **recover** and resume execution at an indeterminate later time.
- There is no assumption of data loss or corruption upon recovery, but the system must handle potential inconsistencies that arise due to recovery delays.

At this stage, we do not consider **Byzantine failures**, where nodes may behave arbitrarily, such as providing false data or actively disrupting consensus. However, Byzantine fault tolerance may be explored in later development phases.

## Communication Links in Our System Model

Communication between nodes is facilitated by **point-to-point links**, which exhibit the following characteristics:
- Each link provides **FIFO (first-in, first-out) ordering** of messages, ensuring that messages sent in sequence from one node to another arrive in the same order.
- Links can only deliver messages that were **explicitly sent** by a node—messages are not fabricated or altered in transit.
- However, links are **not guaranteed to be reliable**:
  - Messages may experience **arbitrary delays** before being delivered.
  - Messages may be **lost** due to network failures.
  - **Network partitions** can occur, where a subset of nodes becomes temporarily disconnected from the rest of the system. During such partitions, messages may be delayed indefinitely or lost until the partition is resolved.

## Timing and Ordering Assumptions

Time plays a crucial role in defining the behavior of distributed systems. Our model includes specific **timing assumptions** that influence how processes coordinate and synchronize:
- Creek operates under a **synchronous system model**, which means:
  - Processes execute in **lock-step**, progressing in a coordinated manner.
  - There is a **known upper bound** on the time required for message transmission.
  - Each process maintains an **accurate internal clock** that governs execution and synchronization.
- Additionally, we assume that **clocks are initially synchronized** across all nodes. However, handling scenarios with **unsynchronized clocks** is a future goal for improvement.

These assumptions enable Creek to implement predictable timing mechanisms while acknowledging potential network disruptions and recovery scenarios. The structured approach to failures, messaging, and synchronization ensures the system remains resilient and performs reliably in distributed environments.

