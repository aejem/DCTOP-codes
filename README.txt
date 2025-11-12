README – Evaluation of DCTOP, LCR, and Raft

Overview

This package contains the simulation codes for the paper:

“Evaluation of an Efficient Ring-based Total Order Protocol in a Fairness-Controlled Environment”

The evaluation compares the performance of:

DCTOP (our proposed protocol)

LCR (Logical Clock and Ring protocol)

Raft (leader-based order protocol)

across multiple configurations, focusing on latency, throughput, and ensuring fairness.


Evaluation Metrics

The following metrics were used in the experiments:

Latency – Time taken for requests to be processed under varying levels of concurrency.

Throughput – Number of messages processed per unit time.

Fairness – Evenness of message sending responsibilities among replicas.

To assess the evaluation we implemented a customised Discrete event simulation codes using JAVA programming language for DCTOP, LCR, and Raft.


Key Findings
DCTOP achieved consistently lower latency compared to LCR across all configurations.

Fairness was preserved in DCTOP and LCR with balanced contribution across replicas.

Raft showed predictable performance under low concurrency but higher overhead compared to ring-based protocols.

License
All figures, data, and code are original and created by the authors. They may be reused for academic purposes with proper citation of the manuscript.