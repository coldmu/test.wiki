flowchart TD
    subgraph System_A ["🏢 SYSTEM A"]
        A_App["System A Application"]
    end

    subgraph System_B ["⚙️ SYSTEM B"]
        Kafka_Req[["Kafka (Request Topic)"]]
        Kafka_Res[["Kafka (Result Topic)"]]
        B_Exec["Remote Script Executor"]
        B_DB[("Stored ID/PW DB")]
    end

    Target(("🖥️ Target Equipment"))

    %% Flow
    A_App -- "1. CMDB ID & 스크립트명 전달" --> Kafka_Req
    Kafka_Req --> B_Exec
    B_DB -. "내부 계정정보 참조" .-> B_Exec
    B_Exec -- "2. 원격 스크립트 수행" --> Target
    B_Exec -- "3. 실행 결과 저장" --> Kafka_Res
    Kafka_Res -- "4. 결과 Consume" --> A_App

    %% Styling
    classDef sysA fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px;
    classDef sysB fill:#fbe9e7,stroke:#e64a19,stroke-width:2px;
    classDef kafka fill:#fff3e0,stroke:#f57c00,stroke-width:2px,stroke-dasharray: 5 5;
    
    class A_App sysA;
    class B_Exec,B_DB sysB;
    class Kafka_Req,Kafka_Res kafka;



flowchart TD
    subgraph System_A ["🏢 SYSTEM A (Control & Security)"]
        A_App["System A Application"]
        A_API{"System A API Server"}
        KMS["KMS (Key Management)"]
        EncDB[("Encrypted DB")]
    end

    subgraph System_C ["🚀 SYSTEM C (Execution)"]
        C_Exec["Remote Command Executor"]
    end

    Target(("🖥️ Target Equipment"))

    %% Flow
    A_App -- "1. CMDB ID & 명령어 전달" --> C_Exec
    C_Exec -- "2. IP/ID/PW 요청 (API Call)" --> A_API
    
    A_API -. "키 요청" .-> KMS
    KMS -. "복호화" .-> EncDB
    EncDB -. "IP/ID/PW 추출" .-> A_API
    
    A_API -- "3. IP/ID/PW 리턴" --> C_Exec
    C_Exec -- "4-1. 원격 명령어 수행" --> Target
    Target -. "실행 아웃풋" .-> C_Exec
    C_Exec -- "4-2. 실행 결과 리턴" --> A_App

    %% Styling
    classDef sysA fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px;
    classDef sysC fill:#e8f5e9,stroke:#43a047,stroke-width:2px;
    classDef sec fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    
    class A_App,A_API sysA;
    class C_Exec sysC;
    class KMS,EncDB sec;