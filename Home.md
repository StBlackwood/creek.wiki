# Welcome to CreekDB

**CreekDB** is a distributed key-value store designed for **scalability, fault tolerance, and configurability**. It evolves through carefully structured phases, transitioning from a basic TCP-based key-value store to a fully distributed, high-availability database system.

## **Project Overview**
CreekDB is built with the goal of providing a **flexible and efficient distributed database**. It focuses on:
- **Reliability** – Crash-recovery mechanisms and fault tolerance.
- **Scalability** – Supporting data partitioning and distributed nodes.
- **Consistency Configurability** – Enabling trade-offs between strong and eventual consistency.
- **Self-healing Mechanisms** – Exploring autonomous cluster management solutions.

The system is evolving through various **development milestones**, each adding new features and improvements.

## **Key Features**
- A **deterministic execution model** that ensures predictable state transitions.
- A **crash-recovery model** to handle server failures.
- **Read replicas** to enhance read performance.
- **Message synchronization and partition handling** to ensure data consistency.
- **Configurable consistency models**, allowing users to toggle between strict and relaxed consistency guarantees.
- **Sharding and partitioning**, distributing data across multiple nodes.
- **Cluster management**, with plans to integrate dynamic node discovery and reconfiguration.

## **Wiki Contents**
To better understand the architecture, evolution, and technical details of CreekDB, explore the following pages:

### **📌 System Architecture**
- [***Architecture - System Model***](https://github.com/StBlackwood/creek/wiki/Architecture-%E2%80%90-System-Mode)  
  Learn about CreekDB’s **fundamental system assumptions**, including node behavior, communication links, failure models, and timing assumptions.

### **📌 Project Evolution & Roadmap**
- [***Project Roadmap: Evolution and Milestones of CreekDB***](https://github.com/StBlackwood/creek/wiki/Project-Roadmap:-Evolution-and-Milestones-of-CreekDB)  
  Follow the step-by-step **progression of CreekDB** from a basic TCP server to a fully distributed and configurable key-value store.

## **Contributing to CreekDB**
We welcome contributions from the community! If you're interested in contributing, please check out the project's **issues and milestones** to see what’s currently being worked on.

## **Getting Started**
- **Clone the repository**: `git clone https://github.com/StBlackwood/creek.git`
- **Build and run the server** (instructions in README.md)
- **Explore the architecture and roadmap** via the Wiki pages

For further details, refer to the respective wiki pages or raise a discussion in the repository. Let's build a **highly scalable and configurable** distributed system together!