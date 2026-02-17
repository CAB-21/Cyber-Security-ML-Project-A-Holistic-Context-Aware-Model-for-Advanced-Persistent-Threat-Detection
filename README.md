Problem Statement

Advanced Persistent Threats (APTs) represent a critical challenge to modern cybersecurity, employing a range of stealthy and coordinated tactics to infiltrate, persist within, and extract data from target networks. Traditional security systems, which often analyze events in isolation, struggle to detect these multi-stage attacks where adversaries "live off the land" by using legitimate tools and protocols to mask their activities.
This project addresses the challenge of detecting a broad spectrum of APT tactics by analyzing their behavioral patterns as a sequence of events rather than isolated alerts. The scope includes five critical threat vectors that form a common attack lifecycle:
1.	Lateral Movement: The horizontal traversal across a network using techniques like PsExec over SMB to compromise additional systems and expand an attacker's foothold.
2.	Privilege Escalation: The elevation of user permissions to gain administrative or system-level control, a necessary step for accessing sensitive resources and disabling security controls.
3.	Command and Control (C&C) Traffic: The covert communication channel between a compromised internal host and an external attacker-controlled server, often characterized by periodic, low-and-slow "heartbeat" signals designed to evade detection.
4.	Botnet Behavior: The coordinated activity of multiple compromised machines (bots), including the use of evasion techniques like Domain Generation Algorithms (DGAs) and Fast-Flux networks to create resilient and hard-to-track C&C infrastructure.
5.	Data Exfiltration: The unauthorized transfer of sensitive data out of the network, which is the ultimate objective of many APT campaigns and is often hidden within legitimate protocols or executed in large, anomalous bursts.
The primary difficulty lies in distinguishing these malicious sequences from the vast volume of benign activity within the LANL Unified Host and Network Data Set, especially given that the dataset is unlabeled and provides no ground truth for malicious events.   

Objectives

The overarching goal is to design and implement an integrated, context-aware detection system that combines the temporal pattern recognition of LSTMs with the relational context provided by a Knowledge Graph. This will be achieved through the following specific objectives:
1.	Detect Core Intrusion Tactics: Develop methodologies to identify the behavioral signatures of Lateral Movement (via remote service creation) and Privilege Escalation (via anomalous privilege assignment).
2.	Detect Command & Control Patterns: Identify the periodic, low-and-slow communication patterns characteristic of C&C channels by analyzing the timing, frequency, and volume of network flows.
3.	Detect Data Exfiltration Anomalies: Identify unusual outbound data flows by modeling baseline traffic and detecting significant deviations in data volume, duration, and protocol usage.   
4.	Detect Botnet Evasion Techniques: Identify the network-level symptoms of botnet activity, such as a single host connecting to a large number of disparate IP addresses (indicative of DGA/Fast-Flux).   
5.	Construct a Holistic Knowledge Graph: Build a comprehensive graph model of the network environment, representing not just users and computers, but also external entities, processes, and privileges, to provide rich contextual data for analysis.
6.	Implement a Graph-Enhanced LSTM Model: Engineer features derived from the Knowledge Graph to enrich event sequences and train an LSTM network to classify these sequences, thereby detecting all five targeted threats.
7.	Develop an Interpretable Pipeline: Create an end-to-end system that transforms raw, unlabeled logs into actionable, interpretable alerts, where detections can be visualized and explained using the Knowledge Graph.

Outcomes

This project will produce a multi-faceted solution for advanced threat detection, delivering the following key outcomes:
1.	A Labeled, Multi-Threat Dataset: A fully processed dataset derived from the LANL logs, synthetically injected with forensically accurate examples of all five targeted APT tactics and structured into labeled sequences for supervised learning.   
2.	An Enterprise-Scale Knowledge Graph: A populated graph data structure that serves as a "digital twin" of the network, mapping the complex relationships between internal and external entities and providing the contextual foundation for the detection model.
3.	A Unified LSTM Detection Model: A single, powerful LSTM model trained to recognize and classify the temporal and contextual patterns of lateral movement, privilege escalation, C&C, data exfiltration, and botnet behaviors.
4.	Comprehensive Performance Metrics: A rigorous evaluation of the model's effectiveness using Precision, Recall, and F1-Score to demonstrate its real-world effectiveness in identifying threats while minimizing false positives.   
5.	An Explanatory Alerting Framework: A system where an LSTM-generated alert (e.g., "Data Exfiltration Detected") can be automatically enriched with a visualization from the Knowledge Graph, showing analysts the complete story: which user on which machine sent an anomalous amount of data to which rare external destination, shortly after making periodic "heartbeat" connections.
Dataset and Threat Model
The project uses an enterprise-style event dataset inspired by LANL authentication and network logs. Each event record contains information such as timestamp, host, user, process name, internal or external communication indicators, network byte statistics, and derived behavioral features (PCA components). The threat model assumes a stealthy adversary capable of lateral movement, low-volume beaconing, privilege escalation, and command-and-control communication over extended time periods.

HOW MALICIOUS BEHAVIOR WAS SIMULATED

The malicious rows exhibit real attack characteristics:

Lateral Movement Patterns
•	DstPort = 445 / 3389 (SMB / RDP)
•	Internal host → internal host

 Living-off-the-Land
•	powershell.exe
•	wmic.exe

 Abnormal Traffic
•	4× longer durations
•	5× higher byte volumes

Attack Patterns and APT Behaviors Observed

Using graph queries, I verified multiple APT-style behaviors, including:

•	APT – 1 Lateral movement via repeated internal host-to-host connections.

•	APT – 2 Privilege escalation

•	APT – 3 Data exfiltration patterns based on asymmetric outbound traffic

•	APT – 4 Botnet and beaconing behavior through low-volume, repeated external connections

•	APT – 5 Command-and-control indicators via persistent host–external communication

Temporal Sequence Extraction
From the Knowledge Graph, I extracted host-centric temporal event sequences, ordered by time. Each sequence captures the evolution of a host’s behavior over multiple events, including process execution context, communication behavior, and graph-derived features. These sequences form the input to the deep learning models.


Deep Learning Models

I implemented and evaluated two models:

1.	LSTM (baseline temporal model) – captures sequential dependencies but processes events only in the forward direction.
2.	Bi-LSTM with Attention (enhanced model) – processes sequences in both forward and backward directions and uses an attention mechanism to focus on the most informative events within each sequence.

RESULTS AND DISCUSSION

1. Experimental Setup (Brief Context)
   
We evaluated a Graph-augmented Temporal Learning framework for detecting Advanced Persistent Threats (APTs) using:
•	Knowledge Graph (KG) built from unified LANL-style event logs
•	Temporal sequences extracted per host from the KG
•	Three models:
1.	Non-KG baseline (raw traffic only)
2.	Unidirectional LSTM
3.	Bi-LSTM with Attention (proposed)
   
The task was binary classification:
•	0 → Benign
•	1 → APT-related activity

Due to the highly imbalanced security setting, we emphasize:
•	Recall
•	F1-score
•	ROC-AUC
rather than raw accuracy.

For proper and detailed context of the project, take a look at the word document uploaded under the title - "A Holistic, Context-Aware Model for Advanced Persistent Threat Detection".

