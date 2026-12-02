# P2P Distributed Inference Topology

This document specifies the peer-to-peer distributed LLM inference architecture in Hanzo Engine.

## Overview
- Pipeline partitioning across multiple independent nodes.
- Dynamic expert routing and activation transport.
- Network-aware execution distinguishing local high-bandwidth links from internet links.
- Fault-tolerance allowing a 3-node partitioned model to tolerate 1 disconnecting node.