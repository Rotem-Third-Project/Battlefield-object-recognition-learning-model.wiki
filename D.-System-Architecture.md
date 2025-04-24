### <div align="right"> [`➔`](E.-Model-Evaluation) </div>
# <div align=center> 시스템 아키텍처 </div>

```mermaid
flowchart TD



    %% 🎮 시뮬레이터

    subgraph Sim_Screen [🧱 시뮬레이터]

        direction TB

        SimInput["이미지 프레임 전송 📸"]

        SimLog["로그 및 상태 정보 📝"]

        SimExec["명령 실행 장치 ⚙️"]

    end



    subgraph FastAPI [📡 FastAPI 서버]

        direction TB

        Receive["이미지 수신 및 명령 처리 📥"]

        HandleLog["로그 정보 처리 ⚙️"]

        subgraph AI_Module [📦 AI 처리 모듈]

            direction TB

            Infer["YOLOv8n 객체 탐지 🔍 + DeepSORT 객체 추적 "]

            Track["자동조준 (Kalman / PID) 🎯"]

            Threat["위협 분석 (Efficientnet b0) ⚠️"]

            Decision["타겟 우선순위 판단 (Priority Q) ✅"]

        end

        Respond["결과 응답 (JSON) 📤"]

    end



    %% 🖥 대시보드

    subgraph Dashboard [🖥️ 실시간 대시보드]

        direction LR

        UI["UI 입력 / 출력 패널 ⌨️"]

        Polling["이미지처리 결과 요청 🔄"]

    end



    %% 👤 사용자

    User[사용자 🧑]



    %% 🔗 흐름



    Infer --> Track

    Infer --> Threat

    Threat --> Decision



    SimInput -- POST --> Receive

    SimLog -- POST --> HandleLog

    HandleLog -- 로그 표시 --> UI



    Receive -- 이미지 --> AI_Module

    AI_Module -- AI 처리 결과 --> Respond



    Respond -- 결과 --> Polling

    Polling -- 결과 표시 --> UI

    UI -- 입력 --> Receive



    Receive -- GET --> SimExec

    



    User -- 상호작용 --> Dashboard

    UI -- 정보 표시 --> User



    %% 🎨 스타일

    classDef simStyle fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px;

    classDef apiStyle fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px;

    classDef modelStyle fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px;

    classDef uiStyle fill:#F1F8E9,stroke:#689F38,stroke-width:2px;



    class SimInput,SimLog,SimExec simStyle;

    class Receive,Respond,HandleLog apiStyle;

    class Infer,Track,Threat,Decision modelStyle;

    class UI,Polling uiStyle;



    style Sim_Screen fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px;

    style FastAPI fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px;

    style AI_Module fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px;

    style Dashboard fill:#F1F8E9,stroke:#689F38,stroke-width:2px;

    style User fill:#FFECB3,stroke:#FFC107,stroke-width:2px;
```
