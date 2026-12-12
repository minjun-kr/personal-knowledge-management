Server를 구성한다는 것은 단순히 컴퓨터에 운영체제를 설치하고 애플리케이션을 실행하는 것이 아니다.

**서비스가 요구하는 성능, 가용성, 보안, 확장성을 충족하면서 지속적으로 운영할 수 있는 환경을 구축하는 것**이다.

인프라 관점에서는 크게 다음 10가지 영역을 고려해야 한다.

## **1. Server 구성 요소**

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20365%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%225%22%20width%3D%22330%22%20height%3D%2250%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.10%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%220.7%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2225%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EApplication%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2242%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.75%22%3EWeb%20Server%20%C2%B7%20WAS%20%C2%B7%20Database%3C%2Ftext%3E%3Crect%20x%3D%225%22%20y%3D%2265%22%20width%3D%22330%22%20height%3D%2250%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.10%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%220.7%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2285%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ERuntime%20%26amp%3B%20Middleware%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22102%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.75%22%3EJVM%20%C2%B7%20Nginx%20%C2%B7%20Connection%20Pool%3C%2Ftext%3E%3Crect%20x%3D%225%22%20y%3D%22125%22%20width%3D%22330%22%20height%3D%2250%22%20rx%3D%226%22%20fill%3D%22%233575b8%22%20fill-opacity%3D%220.10%22%20stroke%3D%22%233575b8%22%20stroke-opacity%3D%220.7%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22145%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EOperating%20System%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22162%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.75%22%3EKernel%20%C2%B7%20Process%20%C2%B7%20Memory%20%C2%B7%20File%20System%3C%2Ftext%3E%3Crect%20x%3D%225%22%20y%3D%22185%22%20width%3D%22330%22%20height%3D%2250%22%20rx%3D%226%22%20fill%3D%22%233575b8%22%20fill-opacity%3D%220.10%22%20stroke%3D%22%233575b8%22%20stroke-opacity%3D%220.7%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22205%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EHardware%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22222%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.75%22%3ECPU%20%C2%B7%20RAM%20%C2%B7%20Storage%20%C2%B7%20NIC%3C%2Ftext%3E%3Crect%20x%3D%225%22%20y%3D%22245%22%20width%3D%22330%22%20height%3D%2250%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.10%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%220.7%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22265%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EPhysical%20Infrastructure%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22282%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.75%22%3EPower%20%C2%B7%20Cooling%20%C2%B7%20Rack%20%C2%B7%20Data%20Center%3C%2Ftext%3E%3Crect%20x%3D%225%22%20y%3D%22310%22%20width%3D%22106%22%20height%3D%2242%22%20rx%3D%225%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.10%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.6%22%2F%3E%3Ctext%20x%3D%2258%22%20y%3D%22335%22%20font-size%3D%2212%22%20font-weight%3D%22500%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ENetwork%3C%2Ftext%3E%3Crect%20x%3D%22117%22%20y%3D%22310%22%20width%3D%22106%22%20height%3D%2242%22%20rx%3D%225%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.10%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.6%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22335%22%20font-size%3D%2212%22%20font-weight%3D%22500%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESecurity%3C%2Ftext%3E%3Crect%20x%3D%22229%22%20y%3D%22310%22%20width%3D%22106%22%20height%3D%2242%22%20rx%3D%225%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.10%22%20stroke%3D%22%230d9488%22%20stroke-opacity%3D%22.6%22%2F%3E%3Ctext%20x%3D%22282%22%20y%3D%22335%22%20font-size%3D%2212%22%20font-weight%3D%22500%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EOperations%3C%2Ftext%3E%3C%2Fsvg%3E)

## **2. 요구사항 (Requirements)**

서버를 구성하기 전에 가장 먼저 서버의 목적을 정의해야 한다.

요구사항에 따라 하드웨어부터 운영 방식까지 달라진다.

| 고려사항         | 설명                          |
| ------------ | --------------------------- |
| Purpose      | Web, WAS, DB, File 등 서버의 목적 |
| Traffic      | 예상 요청량 및 최대 트래픽             |
| Concurrency  | 동시 처리해야 하는 요청 수             |
| Latency      | 허용 가능한 응답 시간                |
| Throughput   | 단위 시간당 처리량                  |
| Availability | 서비스 가용성 목표                  |
| Data Volume  | 데이터 저장량 및 증가량               |
| Budget       | 구축 및 유지보수 비용                |

이러한 요구사항은 이후 서버의 용량을 산정하는 Capacity Planning의 기준이 된다.

## **3. 하드웨어 (Hardware)**

서버가 사용할 물리적인 컴퓨팅 자원을 결정한다.

| 구성 요소        | 주요 고려사항              |
| ------------ | -------------------- |
| CPU          | 코어 수, 클럭, 아키텍처       |
| Memory       | 용량, 대역폭, ECC 지원      |
| Storage      | HDD, SSD, NVMe, IOPS |
| NIC          | 네트워크 대역폭             |
| Motherboard  | 확장성, 하드웨어 호환성        |
| Power Supply | 전력 효율, 전원 이중화        |
| Cooling      | 발열 및 냉각 방식           |

서버의 역할에 따라 중요한 자원이 달라진다.

| 서버 종류              | 주요 자원            |
| ------------------ | ---------------- |
| Web Server         | Network, CPU     |
| Application Server | CPU, Memory      |
| Database Server    | Memory, Disk I/O |
| File Server        | Storage, Network |
| AI Server          | GPU, VRAM        |

관련 학습 개념: CPU Architecture, NUMA, RAID, IOPS, ECC Memory, Bottleneck

## **4. 운영체제 (Operating System)**

하드웨어 자원을 관리하고 애플리케이션이 실행될 수 있는 환경을 제공한다.

| 고려사항                | 설명                            |
| ------------------- | ----------------------------- |
| OS Selection        | Linux, Windows, Unix          |
| Distribution        | Rocky Linux, Ubuntu, Debian 등 |
| Kernel              | 하드웨어 및 시스템 자원 관리              |
| Process Management  | 프로세스 및 스레드 관리                 |
| Memory Management   | 가상 메모리, Swap, Page Cache      |
| File System         | ext4, XFS, ZFS 등              |
| Service Management  | 서비스 시작, 종료, 재시작               |
| Resource Management | 프로세스별 자원 제한                   |
| Package Management  | 소프트웨어 설치 및 업데이트               |

관련 학습 개념: Kernel, System Call, Process, Thread, Virtual Memory, systemd, cgroups, ulimit

## **5. 네트워크 (Network)**

외부 사용자 및 다른 서버와 통신할 수 있는 환경을 구성한다.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20242%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%22105%22%20y%3D%225%22%20width%3D%22130%22%20height%3D%2231%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2225%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3EClient%3C%2Ftext%3E%3Crect%20x%3D%22105%22%20y%3D%2247%22%20width%3D%22130%22%20height%3D%2231%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2267%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3EDNS%20%2F%20Internet%3C%2Ftext%3E%3Crect%20x%3D%22105%22%20y%3D%2289%22%20width%3D%22130%22%20height%3D%2231%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22109%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3EFirewall%3C%2Ftext%3E%3Crect%20x%3D%22105%22%20y%3D%22131%22%20width%3D%22130%22%20height%3D%2231%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22151%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3ELoad%20Balancer%3C%2Ftext%3E%3Crect%20x%3D%2216%22%20y%3D%22182%22%20width%3D%22140%22%20height%3D%2231%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2286%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3EServer%20A%3C%2Ftext%3E%3Crect%20x%3D%22184%22%20y%3D%22182%22%20width%3D%22140%22%20height%3D%2231%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22254%22%20y%3D%22202%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3EServer%20B%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2036%20V47%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Cpath%20d%3D%22M170%2078%20V89%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Cpath%20d%3D%22M170%20120%20V131%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Cpath%20d%3D%22M170%20162%20V172%20H86%20V182%20M170%20172%20H254%20V182%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20opacity%3D%22.6%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22232%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3EPrivate%20Network%3C%2Ftext%3E%3C%2Fsvg%3E)

| 고려사항           | 설명               |
| -------------- | ---------------- |
| IP Address     | 서버 주소 및 주소 할당 방식 |
| Subnet         | 네트워크 분리          |
| Routing        | 패킷 전달 경로         |
| DNS            | 도메인 이름 해석        |
| Port           | 서비스별 통신 포트       |
| Firewall       | 네트워크 접근 제어       |
| Bandwidth      | 네트워크 전송 용량       |
| Load Balancing | 트래픽 분산           |
| TLS            | 통신 암호화           |

관련 학습 개념: OSI 7 Layer, TCP/IP, Socket, NAT, DHCP, VLAN, Reverse Proxy

## **6. 스토리지 (Storage)**

데이터를 어떻게 저장하고 관리할 것인지 결정한다.

| 고려사항        | 설명                      |
| ----------- | ----------------------- |
| Capacity    | 저장 공간                   |
| Performance | 읽기·쓰기 속도, IOPS, Latency |
| Partition   | 디스크 공간 분할               |
| File System | 데이터 저장 및 관리 방식          |
| Redundancy  | 디스크 장애 대응               |
| Backup      | 데이터 백업                  |
| Recovery    | 데이터 복구                  |
| Persistence | 데이터 영속성                 |

스토리지 구성 방식도 고려해야 한다.

- DAS: 서버에 직접 연결된 스토리지
- NAS: 네트워크를 통한 파일 단위 스토리지
- SAN: 네트워크를 통한 블록 단위 스토리지
- Object Storage: 객체 단위 스토리지

관련 학습 개념: RAID, LVM, Mount, Block Storage, File Storage, Object Storage, Snapshot

## **7. 보안 (Security)**

서버와 데이터에 대한 비인가 접근 및 공격을 방지한다.

| 고려사항              | 설명                    |
| ----------------- | --------------------- |
| Authentication    | 사용자 인증                |
| Authorization     | 사용자 권한 관리             |
| Access Control    | 서버 접근 제한              |
| Encryption        | 데이터 및 통신 암호화          |
| OS Hardening      | 운영체제 보안 강화            |
| Patch Management  | 보안 패치 관리              |
| Secret Management | 비밀번호, 인증서, API Key 관리 |
| Audit             | 접근 및 행위 기록            |

관련 학습 개념: SSH, PAM, SELinux, ACL, TLS, PKI, RBAC, Least Privilege

## **8. 가용성 및 확장성 (Availability & Scalability)**

서버 장애와 서비스의 성장에 대응할 수 있는 구조를 설계한다.


![[Pasted image 20261212175625.png]]

| 고려사항              | 설명                |
| ----------------- | ----------------- |
| Redundancy        | 구성 요소 이중화         |
| SPOF              | 단일 장애점 제거         |
| Failover          | 장애 발생 시 대체 시스템 전환 |
| Replication       | 데이터 복제            |
| Fault Tolerance   | 장애 상황에서도 기능 유지    |
| Scalability       | 부하 증가에 대한 확장      |
| Disaster Recovery | 재해 발생 시 서비스 복구    |
| RPO               | 허용 가능한 데이터 손실 시점  |
| RTO               | 목표 서비스 복구 시간      |

가용성 목표에 따라 서버 구성의 복잡도와 비용이 증가한다.

| 가용성     | 연간 허용 중단 시간 |
| ------- | ----------- |
| 99%     | 87시간 36분    |
| 99.9%   | 8시간 46분     |
| 99.99%  | 52분 34초     |
| 99.999% | 5분 15초      |

## **9. 모니터링 및 운영 (Monitoring & Operations)**

서버는 구축하는 것보다 안정적으로 운영하는 것이 더 중요하다.

| 고려사항                | 설명                            |
| ------------------- | ----------------------------- |
| Metrics             | CPU, Memory, Disk, Network 지표 |
| Logging             | 시스템 및 애플리케이션 로그               |
| Tracing             | 요청 처리 경로 추적                   |
| Health Check        | 서비스 상태 확인                     |
| Alerting            | 이상 상태 알림                      |
| Deployment          | 애플리케이션 배포                     |
| Rollback            | 이전 버전으로 복구                    |
| Automation          | 반복 작업 자동화                     |
| Incident Management | 장애 대응 및 원인 분석                 |
| Capacity Planning   | 자원 사용량 예측 및 증설                |

관련 학습 개념: Observability, SLI, SLO, SLA, Golden Signals, USE Method, RED Method

## **10. 서버 구축 방식 (Provisioning)**

앞서 정의한 요구사항을 어떤 환경에서 구현할 것인지 결정한다.

| 구축 방식                   | 특징                     |
| ----------------------- | ---------------------- |
| Bare Metal              | 물리 서버에 운영체제 직접 설치      |
| Virtual Machine         | 하이퍼바이저를 통한 가상 서버 구성    |
| Container               | 운영체제 커널을 공유하는 격리 환경    |
| Cloud                   | 외부 사업자의 인프라 자원 활용      |
| Container Orchestration | 다수의 컨테이너를 자동으로 관리      |
| Serverless              | 서버 관리의 상당 부분을 사업자에게 위임 |

이 방식들은 서로 배타적이지 않다.
물리 서버 위에 가상 머신을 구성하고 그 위에서 컨테이너를 운영할 수도 있다.

관련 학습 개념: Hypervisor, Virtualization, Container, Namespace, cgroups, IaC

## **11. 물리적 환경 및 비용 (Physical Environment & Cost)**

실제 서버를 직접 운영한다면 소프트웨어 외적인 요소도 고려해야 한다.

| 고려사항              | 설명           |
| ----------------- | ------------ |
| Power             | 전력 공급 및 소비량  |
| UPS               | 정전 시 전력 공급   |
| Cooling           | 냉각 및 온도 관리   |
| Rack              | 서버 설치 공간     |
| Physical Security | 물리적 접근 통제    |
| CAPEX             | 초기 구축 비용     |
| OPEX              | 지속적인 운영 비용   |
| TCO               | 전체 소유 비용     |
| Maintenance       | 장비 유지보수 및 교체 |
