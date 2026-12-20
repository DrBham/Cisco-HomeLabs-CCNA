# 1.2 Hypervisors, Virtual Machines and Containers

**Exam topic:** Describe the role and function of hypervisors, virtual machines, and containers.

**Domain:** 1.0 Network Infrastructure and Connectivity (25%) · **Status:** Baseline theory · **Lab:** none (theory topic)

> [!NOTE]
> This page is the baseline theory, collected from the sources listed at the bottom. It will be replaced by my own explanation once I have studied the topic.

## 📝 Plain summary

One physical server can run many separate "computers" at once. A **hypervisor** splits the server's CPU, memory, disk and network among several **virtual machines (VMs)**, and each VM runs its own operating system. A **container** is lighter: it packages one application with everything it needs, but shares the operating system kernel of the machine it runs on. Network engineers care because servers, firewalls, routers and wireless controllers now often run as VMs or containers, and they still need network connections.

## 📚 Theory

### Hypervisor

A hypervisor (also called a virtual machine manager) is software, firmware or hardware that creates and runs virtual machines. It lets several operating systems share one physical host and keeps them from disturbing each other [1].

| Type | Runs on | Typical use | Examples [2] |
|---|---|---|---|
| Type 1 (bare metal, native) | Directly on the server hardware | Data centres, servers | VMware vSphere/ESXi, Microsoft Hyper-V, KVM |
| Type 2 (hosted) | As an application on a normal OS | A personal laptop running several OSs | VMware Workstation, Oracle VirtualBox |

### Virtual machine

A VM is a complete computer made in software: virtual CPU, memory, disk and network card, plus its own **guest operating system**. The hypervisor gives each VM its share of the real hardware [3]. A VM can be copied, moved to another host, or rolled back to a snapshot.

### Container

A container is a process that runs in isolation with all the files it needs. It has no operating system to boot, because every container on a machine shares that machine's kernel. This is why containers start in seconds and many fit on one host. VMs give stronger isolation, because the hypervisor separates them at the hardware level; containers are separated only by the shared kernel. Both are often used together: a cloud server is usually a VM that runs many containers [4].

```mermaid
flowchart TB
  subgraph VMs["Virtual machines"]
    direction TB
    A1["App A"] --> G1["Guest OS"]
    A2["App B"] --> G2["Guest OS"]
    G1 --> H["Hypervisor"]
    G2 --> H
    H --> HW1["Server hardware"]
  end
  subgraph CT["Containers"]
    direction TB
    C1["App A + libraries"] --> E["Container engine"]
    C2["App B + libraries"] --> E
    E --> K["Host OS kernel (shared)"]
    K --> HW2["Server hardware"]
  end
```

| | Virtual machine | Container |
|---|---|---|
| Contains | Full guest OS + app | App + its libraries only |
| Kernel | Own kernel | Shared with the host |
| Start time | Minutes (boots an OS) | Seconds |
| Size | Gigabytes | Megabytes |
| Isolation | Strong (hardware boundary) | Weaker (shared kernel) |

### Networking inside a host

Each VM gets one or more **virtual NICs (vNICs)**. The hypervisor connects them to a **virtual switch (vSwitch)**, which works like a Layer 2 switch in software and connects to the server's physical NICs [5]. The physical switch port facing such a server usually carries many VLANs on an 802.1Q trunk (see topic 2.2.d, virtualized hosts).

### Network functions as VMs and containers

Network services that used to be separate boxes, such as firewalls, SD-WAN, WAN optimization and load balancing, can run as **virtual network functions (VNFs)** in a VM or a container [6]. The Cisco IOS XRv Router is one example: a full router that runs as a VM [1].

## 📖 Glossary

| Term | Meaning |
|---|---|
| Host | The physical machine that runs the hypervisor |
| Guest | An operating system running inside a VM |
| Kernel | The core of an operating system that controls the hardware |
| vNIC | A virtual network card inside a VM |
| vSwitch | A software switch inside the hypervisor that connects vNICs |
| Snapshot | A saved state of a VM that it can return to |
| Container image | The read-only package a container is started from |

## 🔗 Sources

1. Cisco, *Cisco IOS XRv Router Installation and Configuration Guide, Release 4.3.2*, chapter "Cisco IOS XRv Router Overview", sections "Benefits of Virtualization Using the Cisco IOS XRv Router" and the definition of "Hypervisor": <https://www.cisco.com/en/US/docs/ios_xr_sw/ios_xrv/install_config/b_xrvr_432_chapter_01.pdf>
2. Red Hat, *What is a hypervisor?*, sections "Types of hypervisors" (type 1 and type 2): <https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor>
3. Cisco, *What Is a Virtual Machine (VM) and How It Works*: <https://www.cisco.com/site/us/en/learn/topics/computing/what-is-a-virtual-machine.html>
4. Docker, *What is a container?*, section "Containers versus virtual machines": <https://docs.docker.com/learn/content/what-is-a-container/>
5. Microsoft Learn, *What is Hyper-V Virtual Switch?* (a software Layer 2 switch that connects VMs to virtual and physical networks): <https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/virtual-switch>
6. Cisco, *What Is Virtualization?*, section "Virtual Network Functions (VNFs)": <https://www.cisco.com/site/us/en/learn/topics/networking/what-is-virtualization.html>
