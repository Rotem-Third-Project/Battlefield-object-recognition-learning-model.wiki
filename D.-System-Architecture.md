```mermaid
%%{ init: { "theme": "default", "flowchart": { "curve": "stepBefore" } } }%%
flowchart TD
    %%---------------------------------
    %% 시뮬레이터 (상단)
    %%---------------------------------
    subgraph Simulator["🧱 시뮬레이터"]
        Frame["화면 출력 📺"]
        Status["상태 정보 송신 🔄"]
        Control["명령 수신 🎯"]
    end

    %%---------------------------------
    %% FastAPI 서버 (중앙)
    subgraph FastAPI["📡 FastAPI 서버"]
        Capture["화면 캡처 (mss) 🖥️"]
        Encode["인코딩 + detect 호출 🔄"]

        subgraph AI["🧠 AI 판단 알고리즘"]
            Detect["YOLO + EfficientNet 추론 🔍"]
            ThreatEval["위협도 평가 🔥"]
            PriorityDecision["우선순위 판단 ✅"]
            AutoAim["자동조준 🎯"]
        end

        ROISetter["ROI 설정"]
        ReceiveSimLog["상태 정보 처리"]
        ReceiveCommand["조준/명령 제공"]
    end

    %%---------------------------------
    %% Dashboard (하단)
    subgraph Dashboard["🖥️ 실시간 대시보드"]
        UI["UI 입력 ⌨️"]
        Stream["영상 스트림 🎥"]
        ROIUpdate["뷰포트 크기 보고 🔄"]
        BBoxRender["BBox 렌더링 🟥"]
        ObjectTable["객체 테이블 📊"]
        HUD["HUD 패널 ⚙️"]
    end

    %%---------------------------------
    %% 데이터 흐름
    %%---------------------------------
    Frame --> Capture
    Capture --> Encode
    Encode --> Detect

    Detect --> ThreatEval
    ThreatEval --> PriorityDecision
    PriorityDecision --> AutoAim
    Detect --> AutoAim

    %% ✅ 주석 화살표들
    PriorityDecision -->|BBox 데이터 제공| BBoxRender
    PriorityDecision -->|객체 테이블 제공| ObjectTable
    Encode -->|영상 스트림 제공| Stream
    ROIUpdate -->|ROI 크기 보고| Capture
    Status -->|상태 정보 송신| ReceiveSimLog

    UI --> FastAPI
    ReceiveSimLog --> HUD
    ReceiveCommand --> Control

    %%---------------------------------
    %% 스타일 클래스 지정 (노드 스타일)
    %%---------------------------------
    classDef simNode fill:#B3E5FC,stroke:#0288D1,stroke-width:2px,color:#004D40
    classDef apiNode fill:#FFE082,stroke:#FB8C00,stroke-width:2px,color:#BF360C
    classDef aiNode fill:#D6E4FF,stroke:#3C7DD9,stroke-width:2px,color:#01579B
    classDef uiNode fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20

    class Frame,Status,Control simNode
    class Capture,Encode,ROISetter,ReceiveSimLog,ReceiveCommand apiNode
    class Detect,ThreatEval,PriorityDecision,AutoAim aiNode
    class UI,Stream,ROIUpdate,BBoxRender,ObjectTable,HUD uiNode

    %%---------------------------------
    %% 서브그래프 색상
    %%---------------------------------
    style Simulator fill:#B3E5FC,stroke:#0288D1,stroke-width:3px,color:#01579B
    style FastAPI fill:#FFE082,stroke:#F57C00,stroke-width:3px,color:#E65100
    style AI fill:#F5F5FF,stroke:#6C63FF,stroke-width:3px
    style Dashboard fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20

    %%---------------------------------
    %% 주석 화살표 스타일 (출발 노드 색상, 굵기 3px)
    %%---------------------------------

    %% PriorityDecision 출발 (AI → 파랑)
    linkStyle 7 stroke:#3C7DD9,stroke-width:3px
    linkStyle 8 stroke:#3C7DD9,stroke-width:3px

    %% Encode 출발 (API → 주황)
    linkStyle 9 stroke:#FB8C00,stroke-width:3px

    %% ROIUpdate 출발 (Dashboard → 초록)
    linkStyle 10 stroke:#2E7D32,stroke-width:3px

    %% Status 출발 (Simulator → 하늘색)
    linkStyle 11 stroke:#0288D1,stroke-width:3px
```