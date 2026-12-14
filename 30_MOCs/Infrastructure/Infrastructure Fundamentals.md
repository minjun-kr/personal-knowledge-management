---
type: moc
status: in-progress
domain: infrastructure
tags:
  - infrastructure
  - fundamentals
---
## 1. Overview

Infrastructure를 구성하는 기본 요소와 컴퓨터 시스템의 동작 원리를 학습한다.

물리적인 하드웨어에서 운영체제, 애플리케이션 실행 환경까지 각 계층의 역할과 상호작용을 이해하는 것을 목표로 한다.

## 2. Learning Objectives

- Infrastructure의 정의와 구성 요소를 이해한다.
- Server의 역할과 종류를 이해한다.
- Hardware의 구성 요소와 동작 원리를 이해한다.
- Operating System의 역할과 내부 구조를 이해한다.
- 애플리케이션이 실행되는 과정을 설명할 수 있다.
- 서비스 요구사항에 따라 서버 사양을 산정할 수 있다.

## 3. Knowledge Map

### 3.1 Infrastructure

- [[Infrastructure]]
- [[Infrastructure Architecture]]
- [[On-Premises Infrastructure]]
- [[Cloud Infrastructure]]
- [[Data Center]]
- [[Infrastructure Evolution]]

### 3.2 Server

- [[Server]]
- [[Server Types]]
- [[Server Architecture]]
- [[Server Hardware Selection]]
- [[Server Environment]]
- [[Server Provisioning]]

### 3.3 Hardware

- [[CPU]]
    - [[CPU Core and Thread]]
    - [[CPU Cache]]
    - [[CPU Architecture]]
    - [[Instruction Set Architecture]]
- [[Memory]]
    - [[RAM]]
    - [[Memory Hierarchy]]
    - [[ECC Memory]]    
- [[Storage]]
    - [[HDD]]
    - [[SSD]]
    - [[NVMe]]
    - [[RAID]]
- [[Network Interface Card]]
- [[Motherboard]]
- [[PCI Express]]
- [[Power Supply Unit]]

### 3.4 Computer Architecture

- [[Computer Architecture]]
- [[Von Neumann Architecture]]
- [[Instruction Cycle]]
- [[Interrupt]]
- [[Input and Output]]
- [[Direct Memory Access]]
- [[Memory Bus]]
- [[Memory Addressing]]

### 3.5 Operating System

- [[Operating System]]
- [[Kernel]]
- [[Kernel Space and User Space]]
- [[System Call]]
- [[Operating System Architecture]]
- [[Linux]]
- [[Linux Distribution]]

### 3.6 Process Management

- [[Program and Process]]
- [[Process]]
- [[Thread]]
- [[Process State]]
- [[Process Control Block]]
- [[CPU Scheduling]]
- [[Context Switching]]
- [[Inter-Process Communication]]
- [[Concurrency and Parallelism]]

### 3.7 Memory Management

- [[Memory Management]]
- [[Physical Memory]]
- [[Virtual Memory]]
- [[Process Memory Layout]]
- [[Paging]]
- [[Page Table]]
- [[Page Fault]]
- [[Memory Management Unit]]
- [[Swap]]
- [[Out of Memory]]

### 3.8 File System and I/O

- [[File System]]
- [[Block Device]]
- [[Inode]]
- [[File Descriptor]]
- [[Journaling]]
- [[Buffer and Cache]]
- [[Page Cache]]
- [[Synchronous and Asynchronous I/O]]
- [[Blocking and Non-Blocking I/O]]

### 3.9 Data Center

- [[Data Center Architecture]]
- [[Server Rack]]
- [[Power Distribution]]
- [[UPS]]
- [[Cooling System]]
- [[Data Center Network]]
- [[Data Center Redundancy]]

### 3.10 Capacity Planning

- [[Capacity Planning]]
- [[Workload Analysis]]
- [[CPU Utilization]]
- [[Memory Utilization]]
- [[Disk IOPS]]
- [[Disk Throughput]]
- [[Network Bandwidth]]
- [[Latency and Throughput]]
- [[Resource Bottleneck]]
- [[Server Sizing]]

## 4. Key Questions

학습 완료 후 다음 질문에 스스로 답할 수 있어야 한다.

### Infrastructure

- Infrastructure란 무엇인가?
- 서비스 운영에 필요한 Infrastructure 구성 요소는 무엇인가?
- Infrastructure는 역사적으로 어떻게 발전해 왔는가?
- On-Premises와 Cloud는 무엇이 다른가?

### Hardware

- Server와 일반 PC의 차이는 무엇인가?
- CPU의 Core 수와 Clock Speed는 어떤 영향을 미치는가?
- CPU와 Memory는 어떻게 상호작용하는가?
- HDD, SSD, NVMe의 차이는 무엇인가?
- 서비스 특성에 따라 Hardware를 어떻게 선택해야 하는가?

### Operating System

- Operating System이 필요한 이유는 무엇인가?
- Kernel은 어떤 역할을 수행하는가?
- 애플리케이션은 어떻게 Hardware 자원에 접근하는가?
- Process와 Thread는 무엇이 다른가?
- Physical Memory보다 큰 Memory 공간을 사용할 수 있는 이유는 무엇인가?
- 파일을 읽고 쓰는 과정에서 어떤 일이 발생하는가?

### Capacity Planning

- 서비스에 필요한 CPU와 Memory는 어떻게 산정하는가?
- 서버의 성능은 어떤 지표로 판단하는가?
- CPU, Memory, Disk, Network 중 병목은 어떻게 구분하는가?
- 트래픽이 증가하면 서버 자원에는 어떤 변화가 발생하는가?