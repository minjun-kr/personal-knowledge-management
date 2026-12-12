**Linux는 컴퓨터의 하드웨어 자원을 관리하고, 소프트웨어가 실행될 수 있는 환경을 제공하는 오픈소스 운영체제 커널(Kernel)이다.**

엄밀하게 말하면 Linux 자체는 운영체제 전체가 아니라 운영체제의 핵심 구성 요소인 커널을 의미한다.
일반적으로는 Linux 커널을 기반으로 구성된 운영체제 전체를 Linux라고 부른다.

## **1. Linux의 탄생과 역사**

Linux를 이해하기 위해서는 UNIX의 역사를 먼저 알아야 한다.

|연도|사건|설명|
|---|---|---|
|1969|UNIX 개발|AT&T 벨 연구소에서 개발|
|1983|GNU 프로젝트 시작|자유롭게 사용할 수 있는 운영체제 개발 추진|
|1987|MINIX 등장|운영체제 교육을 위한 UNIX 계열 시스템|
|1991|Linux 개발|리누스 토르발스가 Linux 커널 공개|
|1992|GPL 라이선스 적용|Linux의 자유로운 사용·수정·배포 보장|
|1993|Linux 배포판 등장|Slackware, Debian 등 등장|
|2000년대|기업 환경 확산|서버 및 기업용 운영체제로 성장|
|2010년대 이후|클라우드 시대|클라우드, 컨테이너, Kubernetes의 기반으로 활용|

Linux는 UNIX의 설계 철학과 인터페이스를 계승하지만, 기존 UNIX의 소스코드를 그대로 가져온 것이 아니라 독립적으로 개발된 커널이다.

## **2. Linux의 구조**

Linux 운영체제 아키텍처

Application

Spring Boot

PostgreSQL

Nginx

System Libraries & Utilities

glibc · Bash · GNU Coreutils · systemd

User Space (사용자 영역)

System Call Interface

Kernel Space (커널 영역)

## **Linux Kernel**

Process Management

Memory Management

File System

Network Stack

Device Drivers

Security Management

Hardware

CPU

RAM

Disk

NIC

Linux 운영체제는 크게 Hardware, Kernel Space, User Space로 구분할 수 있다.

|구성 요소|역할|
|---|---|
|Hardware|CPU, RAM, Disk, 네트워크 장치 등 물리적 자원|
|Kernel|하드웨어 자원 관리 및 제어|
|System Call|사용자 프로그램이 커널의 기능을 요청하는 인터페이스|
|System Library|프로그램이 시스템 기능을 편리하게 사용하도록 지원|
|Shell|사용자와 운영체제가 상호작용하는 인터페이스|
|Application|사용자가 실행하는 소프트웨어|

## **3. Linux Kernel의 주요 역할**

### **3.1 Process Management (프로세스 관리)**

실행 중인 프로그램을 관리하고 CPU 자원을 할당한다.

- 프로세스 및 스레드 생성과 종료
    
- CPU Scheduling
    
- Context Switching
    
- 프로세스 간 통신(IPC)
    

### **3.2 Memory Management (메모리 관리)**

물리적 메모리를 효율적으로 관리하고 각 프로세스에 필요한 메모리를 제공한다.

- Virtual Memory
    
- Paging
    
- Swap
    
- Memory Allocation
    
- OOM Killer
    

### **3.3 File System (파일 시스템)**

저장 장치에 데이터를 저장하고 접근할 수 있도록 관리한다.

- 파일 및 디렉터리 관리
    
- 파일 접근 권한 관리
    
- Disk I/O
    
- VFS(Virtual File System)
    
- ext4, XFS, Btrfs 등의 파일 시스템 지원
    

### **3.4 Network Management (네트워크 관리)**

컴퓨터 간 데이터 통신을 관리한다.

- TCP/IP 프로토콜 처리
    
- Socket 관리
    
- Routing
    
- Packet Filtering
    
- 네트워크 인터페이스 관리
    

### **3.5 Device Management (장치 관리)**

소프트웨어가 하드웨어를 사용할 수 있도록 지원한다.

- Device Driver
    
- Interrupt 처리
    
- Block Device 관리
    
- Character Device 관리
    

### **3.6 Security Management (보안 관리)**

시스템 자원에 대한 접근을 제어하고 프로세스를 보호한다.

- User 및 Group 권한
    
- Access Control
    
- SELinux, AppArmor
    
- Namespace
    
- Capabilities
    

## **4. Linux가 동작하는 방식**

예를 들어 Spring Boot 애플리케이션이 파일을 읽는 상황을 생각해 보자.

Spring Boot Application

Java 파일 읽기 코드 실행

JVM / Native Library

운영체제의 파일 읽기 기능 호출

System Call

openat(), read() 등의 시스템 호출

Linux Kernel

접근 권한 확인 및 파일 시스템 처리

Page Cache / Storage

캐시 또는 저장 장치에서 데이터 조회

조회된 데이터는 다시 애플리케이션으로 반환된다.

애플리케이션은 일반적으로 하드웨어에 직접 접근하지 않는다. Linux 커널에 필요한 작업을 요청하고, 커널이 하드웨어 자원에 대한 접근을 관리한다.

이러한 구조를 통해 여러 프로그램이 동시에 실행되어도 자원을 공유하고 서로의 실행 환경을 보호할 수 있다.

## **5. Linux 배포판(Distribution)**

Linux 커널만으로는 일반적인 운영 환경을 구성하기 어렵다. 따라서 커널에 시스템 라이브러리, 패키지 관리자, 시스템 유틸리티 등을 결합하여 사용할 수 있는 운영체제를 만든다.

이를 **Linux Distribution(Distro)**이라고 한다.

대표적인 배포판 계열 분류 (전체 계보는 아님)

|배포판|특징|주요 활용처|
|---|---|---|
|Debian|안정성, 보수적인 패키지 관리|서버|
|Ubuntu|높은 접근성, 풍부한 문서|개발, 클라우드, 서버|
|RHEL|상용 기술 지원 및 기업용 생태계|엔터프라이즈|
|Rocky Linux|RHEL 호환을 지향하는 무료 배포판|엔터프라이즈 서버|
|AlmaLinux|RHEL과의 ABI 호환성 지향|엔터프라이즈 서버|
|Fedora|새로운 기술의 적극적인 도입|개발, 기술 검증|
|Arch Linux|높은 사용자 자유도|개인 개발 환경|
|Alpine Linux|경량 운영체제|컨테이너|

각 배포판은 동일한 Linux 커널 프로젝트를 기반으로 하지만 패키지 관리 방식, 기본 설정, 지원 정책, 업데이트 주기, 커널 버전 등에서 차이가 있다.

## **6. Linux의 특징**

|특징|설명|
|---|---|
|Open Source|소스코드 열람, 수정, 재배포 가능|
|Multi-user|여러 사용자가 하나의 시스템 사용 가능|
|Multitasking|여러 프로그램을 동시에 실행 가능|
|Portability|다양한 CPU 아키텍처 지원|
|Stability|장기간 운영되는 시스템에 적합|
|Customization|목적에 맞게 운영 환경 구성 가능|
|Automation|CLI와 스크립트 기반 자동화에 적합|
|Scalability|임베디드 장치부터 슈퍼컴퓨터까지 활용 가능|

## **7. Linux의 활용 분야**

Linux는 단순한 PC용 운영체제가 아니라 현대 IT 인프라의 핵심 기반 기술이다.

|분야|활용 사례|
|---|---|
|Web Server|Nginx, Apache|
|Application Server|Spring Boot, Node.js|
|Database Server|Oracle, PostgreSQL, MySQL|
|Cloud Computing|AWS EC2, GCP, Azure|
|Container|Docker, Podman|
|Container Orchestration|Kubernetes|
|Embedded System|자동차, 공유기, IoT|
|Mobile|Android|
|HPC|슈퍼컴퓨터, AI 학습 서버|

특히 Docker의 프로세스 격리와 자원 제한은 Linux 커널의 Namespace와 Cgroups 같은 기능을 활용한다. 현대적인 인프라 기술을 깊이 이해하려면 Linux에 대한 이해가 선행되어야 한다.

## **8. 인프라 엔지니어 관점의 Linux 학습 순서**

인프라 전문가로 성장하기 위해서는 단순히 Linux 명령어를 암기하기보다 운영체제의 내부 동작 원리를 이해하는 것이 중요하다.

1

**STEP 1. Operating System Fundamentals**

Kernel, Process, Thread, Memory, System Call

2

**STEP 2. Linux Fundamentals**

Shell, 파일 시스템 계층, 명령어, 사용자 및 권한

3

**STEP 3. System Administration**

패키지 관리, systemd, 서비스 관리, 부팅 과정

4

**STEP 4. Storage Management**

Partition, Mount, LVM, RAID, File System

5

**STEP 5. Linux Networking**

TCP/IP, Routing, DNS, Socket, Firewall

6

**STEP 6. System Monitoring & Troubleshooting**

CPU, Memory, Disk I/O, Network I/O, Log 분석

7

**STEP 7. Security & Automation**

SSH, SELinux, Shell Script, Ansible

8

**STEP 8. Advanced Linux**

Namespace, Cgroups, eBPF, Kernel Tuning

현재 회사에서 Rocky Linux를 사용하고 있으므로 실습 환경도 Rocky Linux를 중심으로 구성하면 학습 내용을 실무에 적용하기 좋다. 다만 배포판에 종속된 사용법보다 Linux 자체의 동작 원리를 우선적으로 학습하는 것을 추천한다.

**결국 Linux를 공부한다는 것은 컴퓨터의 물리적인 자원을 운영체제가 어떻게 관리하고, 애플리케이션에 어떻게 제공하며, 관리자가 이를 어떻게 제어하는지를 공부하는 것이다.**