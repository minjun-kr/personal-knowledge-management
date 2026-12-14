**Infrastructure**란 특정 시스템이나 서비스가 정상적으로 동작할 수 있도록 지원하는 기반 시설과 자원의 집합을 의미한다.

일반적인 사회에서 도로, 전력, 수도, 통신망이 경제활동을 위한 기반 시설이라면, IT에서 Infrastructure는 애플리케이션과 서비스가 실행되고 운영되기 위한 기반 환경이다.

## **1. IT Infrastructure란?**

IT Infrastructure란 정보 시스템의 실행, 저장, 통신, 관리 및 운영을 지원하는 물리적·논리적 자원의 집합이다.

예를 들어 Spring Boot 애플리케이션을 개발했다고 해서 사용자에게 서비스를 제공할 수 있는 것은 아니다.

애플리케이션을 실행할 서버, 운영체제, 데이터를 저장할 공간, 사용자가 접근할 수 있는 네트워크, 장애를 감지할 수 있는 모니터링 환경 등이 필요하다.

이러한 기반 환경을 IT Infrastructure라고 한다.

![[Pasted image 20261214220112.png]]

## **2. 구성 요소**

| 영역               | 역할                | 주요 구성 요소                           |
| ---------------- | ----------------- | ---------------------------------- |
| Physical         | 물리적 운영 환경 제공      | 데이터센터, 전력, 냉각, 랙                   |
| Compute          | 연산 및 프로그램 실행      | CPU, GPU, RAM, Server              |
| Storage          | 데이터 저장 및 관리       | SSD, HDD, NAS, SAN                 |
| Network          | 시스템 간 데이터 통신      | Switch, Router, DNS, Load Balancer |
| Operating System | 하드웨어 자원 및 프로그램 관리 | Linux, Windows Server              |
| Virtualization   | 물리적 자원의 논리적 분리    | Hypervisor, VM                     |
| Platform         | 애플리케이션 실행 환경 제공   | Docker, Kubernetes, Middleware     |
| Security         | 시스템 및 데이터 보호      | Firewall, IAM, TLS                 |
| Observability    | 시스템 상태 파악         | Metrics, Logs, Traces              |
| Automation       | 인프라 구성 및 운영 자동화   | Terraform, Ansible, CI/CD          |

## **3. 목적**

단순히 애플리케이션을 실행하는 것이 아니라, 서비스를 지속적이고 안정적으로 제공하는 것이다.

|핵심 특성|설명|
|---|---|
|Availability (가용성)|필요할 때 서비스를 이용할 수 있는가?|
|Reliability (신뢰성)|시스템이 의도한 대로 지속적으로 동작하는가?|
|Scalability (확장성)|증가하는 부하에 대응할 수 있는가?|
|Performance (성능)|요구되는 처리량과 응답속도를 만족하는가?|
|Security (보안성)|비인가 접근과 공격으로부터 보호되는가?|
|Maintainability (유지보수성)|시스템을 쉽게 관리하고 변경할 수 있는가?|
|Recoverability (복구 가능성)|장애 발생 시 정상 상태로 복구할 수 있는가?|
|Cost Efficiency (비용 효율성)|적절한 비용으로 운영할 수 있는가?|

인프라를 설계한다는 것은 이러한 특성 사이의 Trade-off를 고려하여 서비스에 적합한 운영 환경을 구성하는 것이다.

## **4. 발전과정**

1. **Bare Metal**
    물리적 서버에 운영체제와 애플리케이션을 직접 설치하여 운영한다.

2. **Virtualization**
    하나의 물리적 서버를 여러 개의 가상 머신으로 분리하여 자원 활용률을 높인다.

3. **Cloud Computing**
    컴퓨팅, 스토리지, 네트워크 등의 자원을 필요에 따라 제공받아 사용한다.

4. **Containerization**
    애플리케이션과 실행 환경을 패키징하고 프로세스 수준에서 격리한다.

5. **Container Orchestration**
    다수의 컨테이너에 대한 배포, 확장, 복구 등을 자동화한다.

6. **Serverless**
    서버의 세부적인 관리 책임을 서비스 제공자에게 위임하고 애플리케이션 실행에 집중한다.


이러한 기술들은 이전 기술을 완전히 대체하는 것이 아니다.