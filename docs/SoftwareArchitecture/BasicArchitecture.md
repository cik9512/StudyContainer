
# Software Architecture (소프트웨어 아키텍처)

## 1. Software Architecture란?

소프트웨어 시스템의 전체적인 구조, 구성 요소, 구성 요소 간의 관계 및 의존성을 정의하는 설계 방식이다.

소프트웨어 아키텍처는 다음과 같은 품질 특성에 영향을 미친다.

- Maintainability: 유지보수성
- Scalability: 확장성
- Reusability: 재사용성
- Testability: 테스트 용이성
- Performance: 성능
- Reliability: 신뢰성
- Modifiability: 변경 용이성
- Deployability: 배포 용이성

모든 요구사항을 만족하는 완벽한 아키텍처는 존재하지 않는다.
시스템의 규모, 목적, 요구사항에 따라 적절한 아키텍처를 선택해야 한다.

---

## 2. 아키텍처 분류

| 설계 관점 | Architecture |
| --- | --- |
| 실행 및 배포 구조 | Monolithic, Modular Monolith, Microservices, SOA |
| 내부 코드 구조 | Layered, Clean, Hexagonal, Onion |
| 기능 확장 구조 | Plugin, Microkernel |
| 통신 및 상호작용 | Client-Server, Event-Driven, Publish-Subscribe |
| 데이터 처리 구조 | Pipe and Filter, Repository, CQRS |
| 분산 처리 구조 | Broker, Peer-to-Peer |
| GUI 설계 패턴 | MVC, MVP, MVVM |

각 아키텍처는 서로 배타적인 관계가 아니며,
하나의 시스템에 여러 아키텍처를 동시에 적용할 수 있다.

---

# 3. 실행 및 배포 구조

## 3.1 Monolithic Architecture

### 개념

소프트웨어의 여러 기능을 하나의 애플리케이션으로 구성하고
하나의 배포 단위로 관리하는 아키텍처이다.

### 구조

    Application
    ├── UI
    ├── Business Logic
    ├── Data Processing
    └── Data Access

### 특징

- 하나의 애플리케이션 단위로 배포
- 기능 간 직접적인 함수 호출 가능
- 일반적으로 동일한 프로세스에서 실행
- 내부적으로 계층 및 모듈 분리 가능

### 장점

- 개발 및 배포가 비교적 간단함
- 네트워크 통신에 따른 오버헤드가 적음
- 디버깅 및 통합 테스트가 비교적 쉬움

### 단점

- 시스템 규모가 커지면 관리가 어려워질 수 있음
- 특정 기능만 독립적으로 배포하기 어려움
- 특정 기능만 독립적으로 확장하기 어려움
- 일부 기능의 장애가 전체 시스템에 영향을 줄 수 있음

### 사용 사례

- 데스크톱 애플리케이션
- 소규모 웹 서비스
- 시험 데이터 분석 프로그램
- 독립 실행형 소프트웨어

---

## 3.2 Modular Monolith Architecture

### 개념

하나의 애플리케이션으로 배포하되,
내부 기능을 독립적인 모듈 단위로 분리하는 아키텍처이다.

### 구조

    Application
    ├── Parsing Module
    ├── Analysis Module
    ├── Visualization Module
    └── Reporting Module

### 특징

- 단일 배포 단위
- 명확한 모듈 경계
- 모듈 간 인터페이스를 통한 상호작용
- Monolithic과 Microservices의 중간적인 선택지

### 장점

- Monolithic의 단순한 배포 구조 유지
- 기능별 유지보수 및 테스트 용이
- 모듈 간 결합도 감소
- 향후 Microservices로 전환하기 유리할 수 있음

### 단점

- 독립적인 서비스 배포는 어려움
- 모듈 경계를 지속적으로 관리해야 함
- 모듈 간 의존성이 증가하면 장점이 감소함

### 사용 사례

- 중대형 데스크톱 애플리케이션
- 복잡한 업무용 소프트웨어
- 데이터 분석 플랫폼
- 중소규모 웹 서비스

---

## 3.3 Microservices Architecture (MSA)

### 개념

전체 시스템을 비즈니스 기능에 따라 여러 독립적인 서비스로
분리하여 개발, 실행, 배포하는 아키텍처이다.

### 구조

    Client
        |
    API Gateway (Optional)
        |
        +-- User Service
        +-- Payment Service
        +-- Order Service
        +-- Notification Service

### 특징

- 서비스별 독립적인 실행 및 배포
- API 또는 메시징을 통한 서비스 간 통신
- 서비스별 독립적인 확장 가능
- 서비스별 데이터 소유권 분리 지향

### 장점

- 특정 서비스만 독립적으로 확장 가능
- 서비스별 개발 및 배포 가능
- 팀 단위의 독립적인 개발에 유리
- 장애 전파를 줄일 수 있음

### 단점

- 네트워크 통신 오버헤드 발생
- 분산 시스템 관리의 복잡성 증가
- 서비스 간 데이터 일관성 관리가 어려움
- 장애 추적 및 디버깅이 어려움
- 배포 및 운영 인프라 필요

### 사용 사례

- 대규모 웹 서비스
- 전자상거래 플랫폼
- 클라우드 기반 서비스
- 대규모 분산 처리 시스템

### 관련 기술

- Docker
- Kubernetes
- REST API
- gRPC
- Message Queue
- API Gateway

---

## 3.4 SOA (Service-Oriented Architecture)

### 개념

시스템의 기능을 재사용 가능한 서비스 단위로 구성하고,
표준화된 인터페이스를 통해 서비스를 연동하는 아키텍처이다.

### 특징

- 서비스 중심의 시스템 구성
- 서로 다른 시스템 간 상호운용성 중시
- 서비스 재사용 및 통합 중시
- ESB(Enterprise Service Bus)를 활용하는 경우가 있음

### 장점

- 기존 시스템 간 연동에 유리
- 서비스 재사용 가능
- 서로 다른 기술로 개발된 시스템 통합 가능

### 단점

- 서비스 간 인터페이스 관리 필요
- 중앙 통합 구조가 복잡해질 수 있음
- 중앙 구성 요소가 병목이 될 수 있음

### SOA vs Microservices

| 구분 | SOA | Microservices |
| --- | --- | --- |
| 주요 목적 | 시스템 통합 및 서비스 재사용 | 독립적인 개발 및 배포 |
| 서비스 규모 | 비교적 큰 서비스 | 비교적 작은 서비스 |
| 통신 | ESB, API, 메시징 등 | API, 메시징 등 |
| 데이터 관리 | 공유 가능 | 서비스별 소유권 분리 지향 |
| 관리 방식 | 중앙 관리 가능 | 분산 관리 지향 |

---

# 4. 내부 코드 구조

## 4.1 Layered Architecture

### 개념

소프트웨어를 역할과 책임에 따라 여러 계층으로 분리하는
아키텍처이다.

### 전통적인 구조

    Presentation Layer
            |
            v
    Business Logic Layer
            |
            v
    Data Access Layer
            |
            v
    Database / File System

### 계층별 역할

- Presentation: 사용자 인터페이스
- Business Logic: 핵심 기능 및 비즈니스 로직
- Data Access: 데이터 접근 및 저장
- Infrastructure: 외부 기술 및 시스템 연동

### 특징

- 역할에 따른 계층 분리
- 전통적인 구조에서는 상위 계층이 하위 계층에 의존
- 계층 간 책임과 접근 범위 정의

### 장점

- 구조가 직관적이고 이해하기 쉬움
- 역할별 코드 관리 가능
- 유지보수 및 기능 분리에 유리

### 단점

- 하위 계층의 변경이 상위 계층에 영향을 줄 수 있음
- 계층을 과도하게 분리하면 불필요한 복잡성 증가
- 핵심 로직이 외부 기술에 의존할 수 있음

### 사용 사례

- 일반적인 업무용 소프트웨어
- 웹 애플리케이션
- 데스크톱 애플리케이션

---

## 4.2 Clean Architecture

### 개념

핵심 비즈니스 로직을 UI, 데이터베이스, 프레임워크 등
외부 기술로부터 독립시키는 아키텍처이다.

넓은 의미에서는 계층형 아키텍처에 해당하며,
계층 간 의존성 방향을 핵심 설계 원칙으로 삼는다.

### 대표적인 구조

    Presentation -----> Application -----> Domain
                              ^
                              |
                       Infrastructure

화살표는 소스코드의 의존성 방향을 의미한다.

### 계층별 역할

| Layer | 역할 |
| --- | --- |
| Domain | 핵심 비즈니스 규칙 및 도메인 모델 |
| Application | Use Case 및 애플리케이션 동작 정의 |
| Infrastructure | 파일, DB, 네트워크 등 외부 기술 구현 |
| Presentation | GUI, 사용자 입력 및 출력 |

계층의 명칭과 개수는 프로젝트에 따라 달라질 수 있다.

### Dependency Rule

- 외부 계층은 내부 계층에 의존할 수 있음
- 내부 계층은 외부 계층에 의존하지 않음
- 핵심 로직은 구체적인 외부 기술에 의존하지 않음
- 인터페이스와 의존성 역전을 활용하여 의존성을 제어함

### 구현 예시

    // Application Layer
    public interface IDataReader
    {
        Data Read();
    }

    public class AnalysisService
    {
        private readonly IDataReader reader;

        public AnalysisService(IDataReader reader)
        {
            this.reader = reader;
        }

        public Data Analyze()
        {
            return reader.Read();
        }
    }

    // Infrastructure Layer
    public class BinaryReader : IDataReader
    {
        public Data Read()
        {
            // Read binary data
        }
    }

    // Composition Root
    var service = new AnalysisService(new BinaryReader());

핵심 분석 로직은 BinaryReader라는 구체적인 구현체가 아닌
IDataReader라는 추상화에 의존한다.

따라서 외부 구현체를 교체하더라도 핵심 분석 로직의 변경을
최소화할 수 있다.

### 장점

- 핵심 로직의 재사용성 향상
- 외부 기술 변경에 대한 영향 최소화
- 유지보수 및 단위 테스트 용이
- 프레임워크 및 UI에 대한 의존성 감소

### 단점

- 초기 설계 비용 증가
- 인터페이스 및 계층 증가
- 단순한 프로그램에는 과도한 설계가 될 수 있음

### 사용 사례

- 장기간 유지보수가 필요한 소프트웨어
- 핵심 로직을 여러 프로그램에서 재사용하는 시스템
- 복잡한 비즈니스 애플리케이션
- 시험 및 데이터 분석 소프트웨어

---

## 4.3 Hexagonal Architecture

### 개념

Port와 Adapter를 통해 핵심 애플리케이션을
외부 시스템 및 기술로부터 분리하는 아키텍처이다.

Ports and Adapters Architecture라고도 한다.

### 구조

    GUI Adapter
        |
    Input Port
        |
    Application Core
        |
    Output Port
        |
    File / DB / Network Adapter

### Port

핵심 애플리케이션과 외부 시스템 간의 상호작용을
정의하는 인터페이스 또는 계약이다.

- Input Port: 외부에서 핵심 기능을 호출하는 규격
- Output Port: 핵심 기능이 외부 기능을 사용하는 규격

### Adapter

Port를 통해 외부 기술과 핵심 애플리케이션을
연결하는 구체적인 구현체이다.

- Input Adapter: GUI, REST Controller, CLI
- Output Adapter: File Reader, DB Repository, Network Client

### 예시

    IDataReader (Output Port)
        ├── BinaryReader (Adapter)
        ├── CsvReader (Adapter)
        └── DatabaseReader (Adapter)

### 장점

- 핵심 로직과 외부 기술 분리
- 외부 구현체 교체 용이
- 테스트용 Adapter 구현 가능
- 다양한 인터페이스 지원 가능

### 단점

- Port와 Adapter 설계 비용 증가
- 추상화가 과도해질 수 있음
- 단순한 시스템에서는 구조가 복잡해질 수 있음

### 사용 사례

- 외부 시스템 연동이 많은 소프트웨어
- 데이터베이스 및 통신 기술 교체가 필요한 시스템
- 테스트 가능성이 중요한 소프트웨어

---

## 4.4 Onion Architecture

### 개념

Domain Model을 중심으로 여러 계층을 구성하고,
모든 의존성이 내부 방향을 향하도록 설계하는 아키텍처이다.

### 구조

    Infrastructure / Presentation
        └── Application Services
                └── Domain Services
                        └── Domain Model

### 특징

- Domain Model 중심의 설계
- 외부 계층에서 내부 계층으로 의존
- 핵심 도메인과 외부 기술 분리
- Dependency Inversion 활용

### 장점

- 도메인 로직의 독립성 확보
- 외부 기술 변경에 대한 영향 감소
- 유지보수 및 테스트 용이

### 단점

- 도메인 모델링에 대한 이해 필요
- 초기 설계 비용 증가
- 단순한 CRUD 프로그램에는 과도할 수 있음

---

## 4.5 Layered vs Clean vs Hexagonal vs Onion

| Architecture | 핵심 관심사 |
| --- | --- |
| Layered | 역할과 책임에 따른 계층 분리 |
| Clean | 핵심 로직 보호 및 의존성 방향 제어 |
| Hexagonal | Port와 Adapter를 통한 외부 시스템 분리 |
| Onion | Domain 중심의 계층 및 의존성 구성 |

Clean, Hexagonal, Onion Architecture는 서로 다른 구조적 표현을
사용하지만 핵심 로직을 외부 기술로부터 독립시킨다는
공통적인 설계 철학을 가지고 있다.

전통적인 Layered Architecture에서도 Dependency Inversion을
적용할 수 있으므로 완전히 배타적인 개념은 아니다.

---

# 5. 기능 확장 구조

## 5.1 Plugin Architecture

### 개념

핵심 프로그램을 변경하지 않고 독립적인 확장 모듈을
추가하여 기능을 확장하는 아키텍처이다.

### 구조

    Core Framework
            |
      Plugin Interface
            |
            +-- Radar Plugin
            +-- Control Plugin
            +-- Logger Plugin
            +-- Analysis Plugin

### 특징

- 공통 인터페이스를 통한 기능 확장
- 핵심 프로그램과 확장 기능 분리
- 정적 또는 동적 로딩 가능
- DLL, Shared Library 등을 활용할 수 있음

### 구현 예시

    public interface IPlugin
    {
        void Initialize();
        void Execute();
        void Shutdown();
    }

각 Plugin은 공통 인터페이스를 구현하며,
Framework는 해당 인터페이스를 통해 Plugin을 실행한다.

### 장점

- 기존 핵심 코드 변경 최소화
- 기능 추가 및 교체 용이
- 기능별 독립적인 개발 가능
- 확장성 및 재사용성 향상

### 단점

- Plugin 간 의존성 관리 필요
- 초기화 및 종료 순서 관리 필요
- 인터페이스 버전 호환성 문제
- 동적 로딩 시 디버깅 복잡성 증가
- Plugin에 대한 보안 및 장애 관리 필요

### 사용 사례

- IDE
- 게임 엔진
- 시뮬레이터
- 시험 및 분석 소프트웨어
- 확장 가능한 개발 프레임워크

---

## 5.2 Microkernel Architecture

### 개념

최소한의 공통 기능을 제공하는 Core System과
독립적인 확장 기능으로 시스템을 구성하는 아키텍처이다.

### 구조

    Microkernel
    ├── Common Services
    ├── Plugin Manager
    ├── Lifecycle Management
    └── Extension Interface
            ├── Plugin A
            ├── Plugin B
            └── Plugin C

### 특징

- 핵심 시스템의 기능을 최소화
- 추가 기능은 외부 모듈로 분리
- Core에서 공통 서비스 및 확장 규격 제공
- Plugin Architecture와 밀접한 관계

### 장점

- 기능 확장 및 교체 용이
- 제품별 기능 구성 가능
- 핵심 시스템의 변경 최소화

### 단점

- Core와 Plugin 간 인터페이스 설계 중요
- Plugin 관리 기능 필요
- 버전 및 호환성 관리 복잡

### 사용 사례

- Eclipse IDE
- 제품별 기능 구성이 필요한 프레임워크
- 모듈 기반 시뮬레이션 시스템

---

## 5.3 Port & Adapter vs Plugin

| 구분 | Port & Adapter | Plugin |
| --- | --- | --- |
| 주요 목적 | 핵심 로직의 독립성 | 기능 확장성 |
| 인터페이스 | 외부 상호작용 규격 | 기능 확장 규격 |
| 구현체 | Adapter | Plugin |
| 동적 로딩 | 필수 아님 | 선택적으로 사용 |
| 별도 라이브러리 | 필수 아님 | 선택적으로 사용 |

두 아키텍처는 동시에 적용할 수 있다.

예를 들어 IDataReader 인터페이스를 정의하고,
이를 구현하는 Reader를 Plugin으로 추가할 수 있다.

---

# 6. 통신 및 상호작용 구조

## 6.1 Client-Server Architecture

### 개념

서비스를 요청하는 Client와 요청을 처리하는 Server를
분리하는 아키텍처이다.

### 구조

    Client A ---+
                |
    Client B ---+-- Server
                |
    Client C ---+

### 특징

- Client는 서비스 요청 및 결과 처리
- Server는 요청 처리 및 서비스 제공
- 네트워크를 통한 통신
- 동기 및 비동기 통신 모두 가능

### 장점

- 중앙 집중적인 데이터 관리 가능
- 여러 Client에서 동일한 서비스 이용 가능
- Client와 Server의 역할 분리

### 단점

- Server 장애가 Client에 영향을 줄 수 있음
- 네트워크 상태에 의존
- Server에 부하가 집중될 수 있음

### 사용 사례

- 웹 서비스
- 원격 제어 시스템
- 데이터베이스 시스템
- 원격 시험 관리 시스템

---

## 6.2 Event-Driven Architecture (EDA)

### 개념

컴포넌트 간의 동작을 직접적인 함수 호출이 아닌
이벤트의 발생과 처리를 중심으로 구성하는 아키텍처이다.

### 구조

    Event Producer
            |
        Event Channel
            |
            +-- Event Consumer A
            +-- Event Consumer B
            +-- Event Consumer C

### 특징

- 이벤트 기반의 컴포넌트 간 상호작용
- 비동기 처리에 적합
- Producer와 Consumer의 결합도 감소
- Event Queue 또는 Event Broker 활용 가능

### 장점

- 컴포넌트 간 결합도 감소
- 비동기 처리 및 확장에 유리
- 새로운 이벤트 처리 기능 추가 용이

### 단점

- 전체 실행 흐름 추적이 어려움
- 이벤트 순서 및 중복 처리 관리 필요
- 동시성 및 데이터 일관성 문제
- 디버깅 복잡성 증가

### 사용 사례

- GUI 이벤트 처리
- 실시간 데이터 처리
- 센서 데이터 처리
- 분산 시스템
- 알림 시스템

---

## 6.3 Publish-Subscribe Architecture

### 개념

Publisher가 데이터를 발행하고,
Subscriber가 관심 있는 데이터를 구독하여 수신하는 구조이다.

### 구조

    Publisher
        |
      Topic
        |
        +-- Subscriber A
        +-- Subscriber B
        +-- Subscriber C

### 특징

- Publisher와 Subscriber의 직접적인 연결 불필요
- Topic 기반 데이터 교환 가능
- 일대다 및 다대다 통신 가능
- Broker 기반 또는 Brokerless 방식 가능

### 장점

- 송신자와 수신자 간 결합도 감소
- 새로운 Subscriber 추가 용이
- 분산 시스템의 데이터 공유에 유리

### 단점

- 메시지 전달 보장 및 순서 관리 필요
- 통신 흐름 추적이 어려울 수 있음
- QoS 및 메시지 관리 필요

### 사용 사례

- ROS
- DDS
- MQTT
- 센서 데이터 공유
- 분산 시뮬레이션

### Event-Driven과의 관계

Event-Driven Architecture는 이벤트 중심으로 시스템을
설계하는 방식이며, Publish-Subscribe는 이벤트 또는
데이터를 전달하기 위한 통신 패턴 중 하나이다.

---

# 7. 데이터 처리 구조

## 7.1 Pipe and Filter Architecture

### 개념

데이터를 여러 독립적인 처리 단계(Filter)에 통과시키고,
각 단계의 결과를 다음 단계로 전달하는 아키텍처이다.

### 구조

    Input Data
        |
    Filter A (Parsing)
        |
    Filter B (Validation)
        |
    Filter C (Analysis)
        |
    Filter D (Reporting)
        |
    Output Data

### 구성 요소

- Filter: 데이터를 처리하는 독립적인 컴포넌트
- Pipe: Filter 간 데이터를 전달하는 연결 구조

### 장점

- 처리 단계별 책임 분리
- 각 Filter의 재사용 가능
- 처리 단계 추가 및 변경 용이
- 독립적인 테스트 가능
- 병렬 및 스트리밍 처리에 활용 가능

### 단점

- 단계 간 데이터 형식 정의 필요
- 데이터 전달 오버헤드 발생 가능
- 복잡한 상태 공유에 적합하지 않을 수 있음
- 전체 처리 지연이 증가할 수 있음

### 사용 사례

- 패킷 데이터 처리
- 로그 분석
- 영상 및 음성 처리
- 컴파일러
- ETL 데이터 파이프라인

---

## 7.2 Repository Architecture

### 개념

여러 컴포넌트가 공통 데이터 저장소를 통해
데이터를 공유하는 아키텍처이다.

### 구조

    Component A ---+
                   |
    Component B ---+-- Shared Repository
                   |
    Component C ---+

### 장점

- 데이터 중앙 관리
- 데이터 공유 및 일관성 관리 용이
- 컴포넌트 간 직접적인 데이터 전달 감소

### 단점

- 저장소에 대한 의존성 증가
- 저장소 장애의 영향이 클 수 있음
- 동시 접근 및 데이터 일관성 관리 필요

### 사용 사례

- 데이터 중심 애플리케이션
- 공통 데이터베이스 기반 시스템
- 개발 도구
- 데이터 분석 시스템

Repository Architecture는 데이터 접근을 추상화하는
Repository Design Pattern과 구분해야 한다.

---

## 7.3 CQRS (Command Query Responsibility Segregation)

### 개념

데이터를 변경하는 Command와 데이터를 조회하는 Query의
책임 및 모델을 분리하는 아키텍처 패턴이다.

### 구조

    Client
       |
       +-- Command --> Write Model
       |
       +-- Query ----> Read Model

### 특징

- Command: 데이터 생성, 수정, 삭제
- Query: 데이터 조회
- 읽기와 쓰기에 서로 다른 모델 사용 가능
- 읽기와 쓰기 저장소를 분리할 수도 있음

### 장점

- 조회 및 변경 로직을 독립적으로 최적화 가능
- 복잡한 비즈니스 로직 분리
- 읽기와 쓰기 부하에 따른 확장 가능

### 단점

- 시스템 구조 복잡성 증가
- 데이터 동기화 문제 발생 가능
- 별도 저장소 사용 시 최종 일관성 관리 필요
- 단순한 CRUD에는 과도할 수 있음

### 사용 사례

- 읽기와 쓰기 부하 차이가 큰 시스템
- 대규모 데이터 조회 서비스
- 복잡한 비즈니스 애플리케이션

---

# 8. 분산 처리 구조

## 8.1 Broker Architecture

### 개념

분산된 컴포넌트 간의 통신을 중개하는 Broker를 통해
요청 또는 메시지를 전달하는 아키텍처이다.

### 구조

    Component A
        |
      Broker
        |
    Component B

### 장점

- 컴포넌트 간 직접적인 의존성 감소
- 분산 시스템 연동 용이
- 통신 방식 및 위치에 대한 추상화 가능

### 단점

- Broker가 병목이 될 수 있음
- Broker 장애 관리 필요
- 추가적인 통신 오버헤드 발생

### 사용 사례

- Message Broker 기반 시스템
- MQTT
- RabbitMQ
- 분산 서비스 연동

---

## 8.2 Peer-to-Peer Architecture (P2P)

### 개념

각 노드가 Client와 Server의 역할을 수행하며
다른 노드와 직접 통신할 수 있는 분산 아키텍처이다.

### 구조

    Node A <----> Node B
       ^             ^
       |             |
       v             v
    Node C <----> Node D

### 장점

- 중앙 서버 의존성 감소
- 노드 간 직접적인 데이터 교환 가능
- 분산 처리 및 자원 공유 가능

### 단점

- 노드 탐색 및 연결 관리 복잡
- 데이터 일관성 관리 어려움
- 보안 및 신뢰성 관리 필요
- 네트워크 상태에 따른 성능 변화

### 사용 사례

- 분산 파일 공유
- 분산 컴퓨팅
- 일부 분산 통신 시스템

---

# 9. GUI Architecture Pattern

## 9.1 MVC (Model-View-Controller)

### 개념

데이터 및 비즈니스 로직, 사용자 인터페이스,
사용자 입력 처리 역할을 분리하는 설계 패턴이다.

### 구성 요소

- Model: 데이터 및 비즈니스 로직
- View: 사용자 인터페이스
- Controller: 사용자 입력 및 동작 처리

### 특징

- Controller가 사용자 입력 처리
- Model의 상태를 View에 반영
- 구체적인 상호작용 방식은 MVC 구현에 따라 달라질 수 있음

### 장점

- UI와 비즈니스 로직 분리
- 역할별 개발 및 유지보수 가능
- Model 재사용 가능

### 단점

- Controller에 로직이 집중될 수 있음
- 복잡한 UI에서는 상태 관리가 어려울 수 있음

### 사용 사례

- ASP.NET MVC
- Spring MVC
- 웹 애플리케이션

---

## 9.2 MVP (Model-View-Presenter)

### 개념

Presenter가 Model과 View 사이의 상호작용을 담당하는
GUI 설계 패턴이다.

### 구조

    View <----> Presenter <----> Model

### 구성 요소

- Model: 데이터 및 비즈니스 로직
- View: 사용자 인터페이스
- Presenter: UI 로직 및 View 제어

### 특징

- Presenter가 View 인터페이스를 통해 UI 제어
- View의 로직을 최소화하는 방식으로 설계 가능
- Presenter를 독립적으로 테스트 가능

### 장점

- UI 로직 분리
- 테스트 용이
- View 교체 및 유지보수에 유리

### 단점

- View 인터페이스 및 Presenter 증가
- 복잡한 화면에서는 Presenter가 비대해질 수 있음

### 사용 사례

- WinForms
- 전통적인 데스크톱 애플리케이션

---

## 9.3 MVVM (Model-View-ViewModel)

### 개념

View와 ViewModel을 Data Binding 등을 통해 연결하여
UI와 UI 로직을 분리하는 설계 패턴이다.

### 구조

    View
      |
      | Data Binding / Command
      |
    ViewModel
      |
    Model

### 구성 요소

- Model: 데이터 및 비즈니스 로직
- View: 사용자 인터페이스
- ViewModel: 화면 상태, UI 로직 및 사용자 명령 처리

### 특징

- View와 ViewModel 간 Data Binding
- ViewModel은 구체적인 View에 의존하지 않도록 설계
- Command를 통한 사용자 동작 처리
- UI 상태 및 표현 로직 관리

### WPF 관련 기술

- XAML
- DataContext
- Data Binding
- INotifyPropertyChanged
- ICommand
- ObservableCollection

### 장점

- UI와 UI 로직 분리
- ViewModel 단위 테스트 가능
- UI 변경에 따른 영향 최소화
- WPF의 Data Binding 기능 활용에 적합

### 단점

- Binding 오류 추적이 어려울 수 있음
- 단순한 화면에서는 구조가 복잡해질 수 있음
- ViewModel이 비대해질 수 있음

### 사용 사례

- WPF
- .NET MAUI
- Avalonia
- Data Binding 기반 GUI 애플리케이션

---

## 9.4 Code-behind

### 개념

UI 이벤트 처리 및 화면 제어 로직을 View에 연결된
코드 파일에서 직접 구현하는 방식이다.

정식 아키텍처라기보다는 UI 구현 방식에 해당한다.

### 장점

- 구조가 단순함
- 초기 개발 속도가 빠름
- 간단한 UI 기능 구현에 적합

### 단점

- UI와 비즈니스 로직이 결합될 수 있음
- 기능 증가에 따른 유지보수 어려움
- UI 로직의 독립적인 테스트 어려움

### 참고

MVVM에서도 화면에만 관련된 애니메이션, 포커스 제어 등의
로직을 Code-behind에서 처리할 수 있다.

Code-behind 자체가 잘못된 설계 방식은 아니다.

---

## 9.5 MVC vs MVP vs MVVM

| 구분 | MVC | MVP | MVVM |
| --- | --- | --- | --- |
| 중간 구성 요소 | Controller | Presenter | ViewModel |
| 주요 역할 | 사용자 입력 처리 | View 제어 | UI 상태 및 로직 관리 |
| View 연동 | 구현 방식에 따라 다름 | View 인터페이스 | Data Binding 등 |
| UI 로직 테스트 | 가능 | 용이 | 용이 |
| 대표 사용처 | Web | WinForms | WPF |

---

# 10. 관련 설계 원칙

## 10.1 SOLID Principles

| 원칙 | 의미 |
| --- | --- |
| SRP | Single Responsibility Principle |
| OCP | Open-Closed Principle |
| LSP | Liskov Substitution Principle |
| ISP | Interface Segregation Principle |
| DIP | Dependency Inversion Principle |

### SRP (단일 책임 원칙)

클래스 또는 모듈은 하나의 책임을 가지며,
변경되어야 하는 이유가 하나여야 한다.

### OCP (개방-폐쇄 원칙)

확장에는 열려 있고 수정에는 닫혀 있어야 한다.

### LSP (리스코프 치환 원칙)

하위 타입은 상위 타입을 사용하는 코드에서
기존 동작의 계약을 깨뜨리지 않고 대체할 수 있어야 한다.

### ISP (인터페이스 분리 원칙)

사용하지 않는 기능에 의존하지 않도록
인터페이스를 적절한 책임 단위로 분리해야 한다.

### DIP (의존성 역전 원칙)

상위 수준 모듈과 하위 수준 모듈은 모두 추상화에 의존해야 한다.
추상화는 구체적인 구현에 의존하지 않아야 한다.

---

## 10.2 DI (Dependency Injection)

### 개념

객체가 필요한 의존 객체를 내부에서 직접 생성하지 않고
외부에서 전달받는 방식이다.

### 직접 의존

    public class Service
    {
        private readonly BinaryReader reader = new();
    }

### 의존성 주입

    public class Service
    {
        private readonly IDataReader reader;

        public Service(IDataReader reader)
        {
            this.reader = reader;
        }
    }

### 장점

- 구현체 교체 용이
- 객체 간 결합도 감소
- 테스트용 Mock 객체 주입 가능
- 객체 생성과 사용 책임 분리

### DIP vs DI

- DIP: 의존성 방향에 관한 설계 원칙
- DI: 의존 객체를 외부에서 전달하는 구현 방식

DI를 사용한다고 해서 반드시 DIP를 만족하는 것은 아니다.

---

## 10.3 IoC (Inversion of Control)

### 개념

객체 생성, 실행 흐름 또는 생명주기 관리 등의 제어권을
외부 Framework나 Container에 위임하는 설계 개념이다.

### 관련 개념

- Dependency Injection
- Framework
- Event Handler
- Callback
- Plugin Lifecycle

DI는 IoC를 구현하는 방법 중 하나이다.

---

## 10.4 Coupling and Cohesion

### Coupling (결합도)

모듈 또는 클래스 간의 의존성 정도이다.

- 낮은 결합도: 변경에 따른 영향이 적음
- 높은 결합도: 변경에 따른 영향이 큼

### Cohesion (응집도)

하나의 모듈 내부 기능들이 동일한 목적과 책임을
얼마나 밀접하게 공유하는지를 나타낸다.

- 높은 응집도: 관련된 기능이 하나의 모듈에 집중
- 낮은 응집도: 서로 관련 없는 기능이 혼재

일반적으로 낮은 결합도와 높은 응집도를 지향한다.

---

## 10.5 기타 설계 원칙

| 원칙 | 설명 |
| --- | --- |
| KISS | 불필요한 복잡성을 피하고 단순하게 설계 |
| DRY | 동일한 지식 및 로직의 불필요한 중복 방지 |
| YAGNI | 현재 필요하지 않은 기능을 미리 구현하지 않음 |
| SoC | Separation of Concerns, 관심사 분리 |
| Encapsulation | 내부 구현을 숨기고 필요한 인터페이스 제공 |
| Composition over Inheritance | 상속보다 객체 조합을 우선적으로 고려 |

---

# 11. Architecture vs Design Pattern

## Software Architecture

시스템 전체 또는 주요 구성 요소의 구조와 관계를 정의한다.

- Clean Architecture
- Microservices Architecture
- Layered Architecture
- Event-Driven Architecture
- Plugin Architecture

## Design Pattern

반복적으로 발생하는 소프트웨어 설계 문제에 대한
일반적인 해결 방법이다.

### Creational Pattern (생성 패턴)

| Pattern | 목적 |
| --- | --- |
| Singleton | 특정 클래스의 인스턴스를 하나로 제한 |
| Factory Method | 객체 생성 책임을 별도의 메서드로 분리 |
| Abstract Factory | 관련된 객체 집합을 생성 |
| Builder | 복잡한 객체를 단계적으로 생성 |
| Prototype | 기존 객체를 복제하여 새로운 객체 생성 |

### Structural Pattern (구조 패턴)

| Pattern | 목적 |
| --- | --- |
| Adapter | 서로 다른 인터페이스를 연결 |
| Bridge | 추상화와 구현을 독립적으로 확장 |
| Composite | 개별 객체와 객체 집합을 동일하게 처리 |
| Decorator | 기존 객체에 기능을 동적으로 추가 |
| Facade | 복잡한 시스템에 단순한 인터페이스 제공 |
| Flyweight | 공통 데이터를 공유하여 메모리 사용량 감소 |
| Proxy | 객체에 대한 접근을 제어 |

### Behavioral Pattern (행위 패턴)

| Pattern | 목적 |
| --- | --- |
| Observer | 상태 변경을 구독 객체에 전달 |
| Strategy | 알고리즘을 독립적으로 정의하고 교체 |
| Command | 요청 또는 동작을 객체로 캡슐화 |
| State | 객체 상태에 따라 동작 변경 |
| Template Method | 알고리즘 구조를 정의하고 일부 단계 확장 |
| Chain of Responsibility | 요청을 여러 처리 객체에 순차적으로 전달 |
| Mediator | 객체 간 상호작용을 중재 |
| Iterator | 내부 구조를 노출하지 않고 요소 순회 |
| Memento | 객체 상태를 저장하고 복원 |
| Visitor | 객체 구조를 변경하지 않고 새로운 연산 추가 |
| Interpreter | 특정 언어의 문법 및 표현식 해석 |

---

# 12. 아키텍처 적용 예시

## 12.1 시험 데이터 분석 소프트웨어

### 적용 가능한 아키텍처

- Monolithic Architecture
- Clean Architecture
- MVVM
- Pipe and Filter Architecture
- Plugin Architecture (선택)

### 구조 예시

    TestDataAnalyzer
    ├── Presentation
    │   ├── Views
    │   ├── ViewModels
    │   └── Commands
    │
    ├── Application
    │   ├── UseCases
    │   ├── Services
    │   └── Interfaces
    │
    ├── Domain
    │   ├── Entities
    │   ├── Models
    │   └── AnalysisRules
    │
    └── Infrastructure
        ├── FileReaders
        ├── BinaryParsers
        ├── ReportGenerators
        └── ExternalLibraries

### 적용 이유

- Monolithic: 독립 실행형 애플리케이션으로 배포
- Clean: 핵심 분석 로직의 독립성 및 재사용성 확보
- MVVM: UI와 UI 로직 분리
- Pipe and Filter: 파싱, 검증, 분석 등의 처리 단계 분리
- Plugin: 새로운 메시지 파서 및 분석 기능 확장

---

## 12.2 장비 시뮬레이터

### 적용 가능한 아키텍처

- Plugin Architecture
- Microkernel Architecture
- Event-Driven Architecture
- Publish-Subscribe Architecture

### 구조 예시

    Simulation Framework
    ├── Core
    │   ├── Lifecycle Manager
    │   ├── Simulation Scheduler
    │   └── Communication Manager
    │
    └── Plugins
        ├── Equipment Model
        ├── Network Interface
        ├── Data Logger
        └── Scenario Controller

### 적용 이유

- 공통 시뮬레이션 기능 재사용
- 장비별 모의 기능 추가 및 교체
- 이벤트 기반의 장비 동작 처리
- 분산 시스템 간 데이터 교환
- 핵심 Framework 변경 최소화

---

## 12.3 대규모 웹 서비스

### 적용 가능한 아키텍처

- Microservices Architecture
- Client-Server Architecture
- Event-Driven Architecture
- Clean Architecture

### 구조 예시

    Web Client
        |
    API Gateway
        |
        +-- User Service
        +-- Payment Service
        +-- Order Service
        +-- Notification Service

각 서비스의 내부에는 독립적으로 Clean Architecture를
적용할 수 있다.

---

# 13. Architecture 선택 기준

| 요구사항 | 고려할 Architecture |
| --- | --- |
| 단순한 개발 및 배포 | Monolithic |
| 단일 배포 및 내부 모듈화 | Modular Monolith |
| 독립적인 서비스 배포 및 확장 | Microservices |
| 기존 시스템 간 통합 | SOA |
| 역할별 계층 분리 | Layered |
| 핵심 로직 재사용 및 보호 | Clean |
| 외부 기술 교체 및 시스템 연동 | Hexagonal |
| 복잡한 도메인 모델 중심 설계 | Onion |
| 독립적인 기능 추가 및 교체 | Plugin |
| 공통 Core 기반 제품 확장 | Microkernel |
| 비동기 이벤트 처리 | Event-Driven |
| 다수 시스템 간 데이터 공유 | Publish-Subscribe |
| 단계별 데이터 처리 | Pipe and Filter |
| 중앙 데이터 공유 | Repository |
| 읽기 및 쓰기 책임 분리 | CQRS |
| GUI와 UI 로직 분리 | MVVM |

---

# 14. 핵심 정리

- Monolithic과 Microservices는 실행 및 배포 구조에 관한 설계이다.
- Layered, Clean, Hexagonal, Onion은 내부 코드 구조와 의존성에 관한 설계이다.
- Plugin과 Microkernel은 기능 확장에 관한 설계이다.
- Event-Driven과 Publish-Subscribe는 컴포넌트 간 상호작용에 관한 설계이다.
- Pipe and Filter는 단계별 데이터 처리에 관한 설계이다.
- MVC, MVP, MVVM은 사용자 인터페이스에 관한 설계 패턴이다.
- SOLID는 객체지향 소프트웨어의 설계 원칙이다.
- DI는 의존 객체를 외부에서 전달하는 구현 방식이다.
- 하나의 소프트웨어에 여러 아키텍처를 동시에 적용할 수 있다.
- 아키텍처는 요구사항과 Trade-off를 고려하여 선택해야 한다.
- 불필요한 추상화와 복잡성을 추가하는 것은 좋은 설계가 아니다.

좋은 아키텍처란 가장 복잡하거나 최신의 아키텍처가 아니라,
시스템의 요구사항을 만족하면서 변경과 확장에 적절하게
대응할 수 있는 아키텍처이다.

---

# 15. References

- Clean Architecture - Robert C. Martin
- Software Architecture in Practice - Len Bass, Paul Clements, Rick Kazman
- Fundamentals of Software Architecture - Mark Richards, Neal Ford
- Design Patterns - Gang of Four
- Patterns of Enterprise Application Architecture - Martin Fowler
- Microsoft Architecture Guides
  - https://learn.microsoft.com/en-us/azure/architecture/
- Microservices Architecture
  - https://microservices.io/
- Hexagonal Architecture - Alistair Cockburn
  - https://alistair.cockburn.us/hexagonal-architecture/
