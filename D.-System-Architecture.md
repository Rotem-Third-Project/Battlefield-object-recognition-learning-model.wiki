```mermaid
%%{ init: { "theme": "default", "flowchart": { "curve": "stepBefore" } } }%%
flowchart TD
    %%---------------------------------
    %% 시뮬레이터 (상단)
    %%---------------------------------
    subgraph Simulator["🧱 시뮬레이터"]
        Frame["화면 출력 📺"]
        Status["상태 정보 전송 (/info) 🔄"]
        Control["명령 수신 (/get_action) 🎯"]
    end

    %%---------------------------------
    %% FastAPI 서버 (중앙)
    %%---------------------------------
    subgraph FastAPI["📡 FastAPI 서버"]
        Capture["화면 캡처 (mss) 🖥️"]
        Encode["인코딩 + detect 호출 🔄"]

        subgraph AI["🧠 AI 판단 알고리즘"]
            Detect["YOLO + EfficientNet 추론 🔍"]
            ThreatEval["위협도 평가 🔥"]
            PriorityDecision["우선순위 판단 ✅"]
            AutoAim["자동조준 🎯"]
        end

        ROISetter["/set_roi 📏"]
        VideoFeed["/video_feed (MJPEG) 🔗"]
        ObjectAPI["/get_detected_objects 📝"]
        ReceiveSimLog["/info 수신 📝"]
        ReceiveCommand["/get_action 제공 🎮"]
    end

    %%---------------------------------
    %% Dashboard (하단)
    %%---------------------------------
    subgraph Dashboard["🖥️ 실시간 대시보드"]
        UI["UI 입력 ⌨️"]
        Stream["영상 스트림 (MJPEG) 🎥"]
        ROIUpdate["뷰포트 크기 보고 🔄"]
        BBoxRender["BBox 렌더링 🟥"]
        ObjectTable["객체 테이블 📊"]
        HUD["HUD 패널 (속도/위치/체력) ⚙️"]
    end

    %%---------------------------------
    %% 데이터 흐름
    %%---------------------------------
    Frame --> Capture
    Capture --> Encode
    Encode --> Detect

    Detect --> ThreatEval
    Detect --> AutoAim
    ThreatEval --> PriorityDecision
    PriorityDecision --> AutoAim

    PriorityDecision --> ObjectAPI
    Encode --> VideoFeed
    VideoFeed --> Stream

    ObjectAPI --> BBoxRender
    ObjectAPI --> ObjectTable

    ROIUpdate --> ROISetter
    ROISetter --> Capture

    UI -- 입력 --> FastAPI

    Status -- POST --> ReceiveSimLog
    ReceiveSimLog --> HUD

    ReceiveCommand --> Control

    %%---------------------------------
    %% 스타일 클래스 지정 (노드 스타일)
    %%---------------------------------
    classDef simNode fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#004D40
    classDef apiNode fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#BF360C
    classDef aiNode fill:#E1BEE7,stroke:#8E24AA,stroke-width:2px,color:#4A148C
    classDef uiNode fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20

    class Frame,Status,Control simNode
    class Capture,Encode,ROISetter,VideoFeed,ObjectAPI,ReceiveSimLog,ReceiveCommand apiNode
    class Detect,ThreatEval,PriorityDecision,AutoAim aiNode
    class UI,Stream,ROIUpdate,BBoxRender,ObjectTable,HUD uiNode

    %%---------------------------------
    %% 서브그래프 스타일 (박스 스타일)
    %% 최신 Mermaid에서는 서브그래프 스타일이 별도로 가능
    %%---------------------------------
    style Simulator fill:#B3E5FC,stroke:#0288D1,stroke-width:3px,color:#01579B
    style FastAPI fill:#FFE082,stroke:#F57C00,stroke-width:3px,color:#E65100
    style AI fill:#F3E5F5,stroke:#6A1B9A,stroke-width:3px,color:#4A148C
    style Dashboard fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20
```