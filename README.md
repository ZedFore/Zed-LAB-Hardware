# Zed-LAB-Hardware
A 6 Node Proxmox Cluster + NAS

This repository documents the physical hardware behind my homelab infrastructure.

The goal of this setup is to create a scalable, energy-efficient, and production-like environment for running virtual machines, containers, and distributed services. This lab serves as a platform for testing ideas, building systems, and gaining hands-on experience with real-world infrastructure.

Core Hardware
Network Backbone
48-Port PoE Switch (Ubiquiti)
Central network distribution
Supports current and future PoE devices (access points, cameras, IoT)
Provides connectivity for all compute and storage components
Compute Cluster
6x Intel NUC Nodes
Configured as a Proxmox cluster
Designed for:
Virtual machines
Containerized workloads (LXC/Docker)
Distributed systems testing
Advantages:
Low power consumption
Compact form factor
Scalable architecture
Storage
Synology NAS (DS220+)
Centralized storage for:
Media
Backups
Shared volumes (NFS/SMB)
Integrated with the cluster for persistent storage
Planned use:
VM and container backups
Shared storage across nodes
Power and Reliability
Uninterruptible Power Supply (UPS)
Protects critical infrastructure
Prevents data loss during power interruptions
Enables controlled shutdown of systems
Purpose of the Lab

This environment is designed to simulate real-world infrastructure on a smaller scale while remaining flexible for experimentation.

Current and planned use cases include:

Virtualization with Proxmox
Network services (e.g., DNS, ad-blocking)
Self-hosted applications (e.g., Nextcloud, Jellyfin)
Infrastructure testing and automation
Storage and backup strategies
Hands-on learning of enterprise-style systems
Design Goals
Replicate real-world infrastructure patterns
Maintain power efficiency and cost-effectiveness
Enable scalability over time
Provide a safe environment for experimentation and failure
