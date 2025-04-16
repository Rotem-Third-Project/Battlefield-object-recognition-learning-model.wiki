# 2. 시스템 구성도 (System Architecture)
## 전체 모듈 구조

본 시스템은 입력 → 인식 → 판단 → 조준 제어 → 시각화의 흐름에 따라 다음과 같은 모듈로 구성된다:

| **모듈명**            | **설명** |
|------------------------|----------|
| 📥 **Input 처리 모듈**     | 시뮬레이터에서 영상 프레임 또는 위치 정보를 수신 |
| 🔍 **객체 탐지 모듈**      | 입력 영상에서 적 전차 등 주요 객체를 탐지 (YOLOv8) |
| 🧠 **목표 추적 모듈**      | 프레임 간 객체를 추적하고 고유 ID를 유지 (DeepSORT) |
| ⚠️ **위협 분석 모듈**      | 적의 조준 방향, 이동 패턴 등으로 위협도를 판단 (Kalman Filter) |
| 🎯 **조준 각도 계산 모듈** | 목표의 위치에 따라 포탑/포신 회전각을 역기구학으로 계산 |
| 🔧 **포신 제어 모듈**      | PID 제어를 통해 조준 각도로 부드럽게 회전 제어 |
| 🔗 **통신 API 모듈**       | 제어 신호 및 결과를 FastAPI 통해 시뮬레이터/UI와 연동 |
| 📊 **UI/대시보드 모듈**    | 탐지/추적/조준/위협 분석 결과를 실시간 시각화 |

## 전체 기능 흐름도

시스템은 입력으로부터 출력까지 다음과 같은 순차적 모듈로 구성되어 있으며,  
각 단계는 독립적으로 실행되되, 전방위적 자동 조준을 위해 유기적으로 연결되어 있음.

1. **📥 Input 처리**  
   - 시뮬레이터 화면 또는 내부 위치 데이터를 기반으로 처리 시작

2. **🔍 객체 탐지 (YOLOv8)**  
   - 화면 내 적 전차 등 객체를 탐지하고 좌표화

3. **🧠 목표 추적 (DeepSORT)**  
   - 프레임 간 객체의 고유 ID를 유지하며 추적

4. **⚠️ 위협 분석 (Kalman Filter)**  
   - 적 전차의 조준 방향, 속도, 궤적을 예측하여 위협 판단

5. **🎯 조준 각도 계산 (IK)**  
   - 타깃의 상대 위치 기반으로 포탑/포신의 회전각 계산

6. **🔧 포신 제어 (PID)**  
   - 계산된 각도에 따라 회전 모터 제어 신호 생성

7. **🔗 FastAPI 통신 모듈**  
   - 제어 명령 및 결과 정보를 시뮬레이터와 UI에 전달

8. **📊 실시간 UI/대시보드**  
   - 탐지/추적/조준 상태를 실시간으로 시각화

📌 아래는 해당 구조를 시각화한 전체 기능 흐름도입니다:
```mermaid
flowchart TD

    %% 🧱 시뮬레이터 입력
    subgraph Sim_Screen ["🧱 시뮬레이터 입력"]
        SimInput[🖼 Simulator Input - 이미지 기반 센서]
    end

    %% ⚙️ 제어 알고리즘 처리 영역
    subgraph AI_Control ["⚙️ 제어 알고리즘 처리 영역"]
        Detect[👁 Object Detection - YOLOv8]
        Track[👣 Object Tracking - DeepSORT]
        Threat[⚠️ Threat Analysis - Kalman Filter]
        Aiming[🎯 Aiming Angle - IK]
        ControlGen[🔧 Turret Control - PID]
    end

    %% 🖥 사용자 인터페이스
    subgraph User_UI ["🖥 사용자 인터페이스"]
        Dashboard[📊 Dashboard - 실시간 UI]
    end

    %% 통신 모듈
    APIConn[🔗 FastAPI 통신 모듈]

    %% 연결 관계
    SimInput --> Detect
    SimInput --> Threat
    Detect --> Track
    Track --> Threat
    Threat --> Aiming
    Aiming --> ControlGen
    ControlGen --> APIConn
    APIConn --> Dashboard

    %% 노드별 스타일 정의 (다채롭게!)
    classDef simInputStyle fill:#FFF5E5,stroke:#FF9900,stroke-width:2px;
    classDef detectStyle fill:#E6F7FF,stroke:#1E90FF,stroke-width:2px;
    classDef trackStyle fill:#F0F5FF,stroke:#6495ED,stroke-width:2px;
    classDef threatStyle fill:#FFF0F5,stroke:#DC143C,stroke-width:2px;
    classDef aimingStyle fill:#F0FFF0,stroke:#2E8B57,stroke-width:2px;
    classDef controlStyle fill:#F5FFFA,stroke:#20B2AA,stroke-width:2px;
    classDef apiStyle fill:#FFF8DC,stroke:#FF8C00,stroke-width:2px;
    classDef uiStyle fill:#FDF5E6,stroke:#DAA520,stroke-width:2px;

    %% 노드에 스타일 적용
    class SimInput simInputStyle;
    class Detect detectStyle;
    class Track trackStyle;
    class Threat threatStyle;
    class Aiming aimingStyle;
    class ControlGen controlStyle;
    class APIConn apiStyle;
    class Dashboard uiStyle;

    %% 서브그래프 스타일
    style Sim_Screen fill:#E6F7FF,stroke:#1E90FF,stroke-width:2px
    style AI_Control fill:#F5F5FF,stroke:#6C63FF,stroke-width:2px
    style User_UI fill:#FFFAE6,stroke:#FF9900,stroke-width:2px
```