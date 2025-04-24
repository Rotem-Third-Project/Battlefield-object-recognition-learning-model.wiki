### <div align="right"> [`➔`](E.-Model-Evaluation) </div>
# <div align=center> 시스템 아키텍처 </div>

```mermaid
flowchart TB
 subgraph Dashboard["🖥️ 실시간 대시보드"]
    direction TB
        UI["UI 입출력 패널 ⌨️"]
        Stream["이미지처리 결과 요청 🔄"]
  end
 subgraph Sim_Screen["🧱 시뮬레이터"]
    direction TB
        SimExec["명령 실행 장치 ⚙️"]
        SimInput["이미지 프레임 전송 📸"]
        SimLog["로그 및 상태 정보 📝"]
  end
 subgraph AI_Module["📦 AI 처리 모듈"]
    direction TB
        Infer["YOLOv8n 객체 탐지 <br> + DeepSORT 객체 추적 🔍"]
        Track["자동조준 <br> (Kalman / PID) 🎯"]
        Threat["위협 분석 <br> (Efficientnet b0) ⚠️"]
        Decision["타겟 우선순위 판단 <br> (Priority Q) ✅"]
  end
 subgraph FastAPI["📡 FastAPI 서버"]
    direction TB
        Receive["이미지 수신 명령 처리 📥"]
        HandleLog["로그 정보 처리 ⚙️"]
        AI_Module
        Respond["결과 응답 (JSON) 📤"]
  end
    User(["사용자 🧑"]) <-- 상호작용 --> Dashboard
    Infer --> Track & Threat
    Threat --> Decision
    Decision --> Respond
    SimInput -- POST --> Receive
    SimLog -- POST --> HandleLog
    HandleLog -- 로그 표시 --> UI
    SimExec -- GET --o Receive
    Receive -- 이미지 --> Infer
    Respond -- 결과 --> Stream
    Stream -- 결과 표시 --> UI
    UI -- 입력 --> Receive
     UI:::uiStyle
     Stream:::uiStyle
     SimExec:::simStyle
     SimInput:::simStyle
     SimLog:::simStyle
     Infer:::modelStyle
     Track:::modelStyle
     Threat:::modelStyle
     Decision:::modelStyle
     Receive:::apiStyle
     HandleLog:::apiStyle
     Respond:::apiStyle
     User:::Rose
    classDef simStyle fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px
    classDef apiStyle fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px
    classDef modelStyle fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px
    classDef uiStyle fill:#F1F8E9,stroke:#689F38,stroke-width:2px
    classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236
    style AI_Module fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px
    style User fill:#FFECB3,stroke:#FFC107,stroke-width:2px
    style Dashboard fill:#F1F8E9,stroke:#689F38,stroke-width:2px
    style Sim_Screen fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px
    style FastAPI fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px
```
