```mermaid
%%{init: { "theme": "default", "flowchart": { "curve": "linear" } } }%%
flowchart TB

    %%---------------------------------
    %% 주석 화살표 먼저 선언
    %%---------------------------------
    ThreatEval -->|BBox 데이터 제공| BBoxRender
    ThreatEval -->|객체 테이블 제공| ObjectTable
    Encode -->|영상 스트림 제공| Stream
    ROIUpdate -->|ROI 크기 보고| Capture
    Status -->|상태 정보 송신| ReceiveSimLog

    %%---------------------------------
    %% 시뮬레이터
    subgraph Simulator["시뮬레이터"]
        Frame["화면 출력"]
        Status["상태 정보 송신"]
        Control["명령 수신"]
    end

    %%---------------------------------
    %% FastAPI 서버
    subgraph FastAPI["📡 FastAPI 서버"]
        Capture["화면 캡처 (mss)"]
        Encode["인코딩 + detect 호출"]

        subgraph AI["AI 판단 알고리즘"]
            Detect["YOLO + EfficientNet 추론"]
            ThreatEval["위협도 평가<br>우선순위 판단"]
            AutoAim["자동조준"]
        end

        ROISetter["ROI 설정"]
        ReceiveSimLog["상태 정보 처리"]
        ReceiveCommand["조준/명령 제공"]
    end

    %%---------------------------------
    %% Dashboard
    subgraph Dashboard["실시간 대시보드"]
        UI["UI 입력"]
        Stream["영상 스트림"]
        ROIUpdate["뷰포트 크기 보고"]
        BBoxRender["BBox 렌더링"]
        ObjectTable["객체 테이블"]
        HUD["HUD 패널"]
    end

    %%---------------------------------
    %% 일반 흐름
    Frame --> Capture
    Capture --> Encode
    Encode --> Detect
    Detect --> ThreatEval
    ThreatEval --> AutoAim
    Detect --> AutoAim

    UI --> ReceiveCommand
    ReceiveSimLog --> HUD
    ReceiveCommand --> Control

    %%---------------------------------
    %% 노드 스타일
    %%---------------------------------
    classDef simNode fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1
    classDef apiNode fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#4E342E
    classDef aiNode fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#212121
    classDef uiNode fill:#E0F7FA,stroke:#00838F,stroke-width:2px,color:#004D40

    %% 노드 적용
    class Frame,Status,Control simNode
    class Capture,Encode,ROISetter,ReceiveSimLog,ReceiveCommand apiNode
    class Detect,ThreatEval,AutoAim aiNode
    class UI,Stream,ROIUpdate,BBoxRender,ObjectTable,HUD uiNode

    %%---------------------------------
    %% 서브그래프 스타일
    %%---------------------------------
    style Simulator fill:#E3F2FD,stroke:#1565C0,stroke-width:3px,color:#0D47A1
    style FastAPI fill:#FFF3E0,stroke:#FB8C00,stroke-width:3px,color:#4E342E
    style AI fill:#ECEFF1,stroke:#455A64,stroke-width:3px,color:#212121
    style Dashboard fill:#E0F7FA,stroke:#00838F,stroke-width:3px,color:#004D40

    %%---------------------------------
    %% 주석 화살표 스타일 → 진한 파랑 강조
    %%---------------------------------
    linkStyle 0 stroke:#1976D2,stroke-width:3px
    linkStyle 1 stroke:#1976D2,stroke-width:3px
    linkStyle 2 stroke:#1976D2,stroke-width:3px
    linkStyle 3 stroke:#1976D2,stroke-width:3px
    linkStyle 4 stroke:#1976D2,stroke-width:3px
```