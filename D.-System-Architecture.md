
# <div align=center> 시스템 아키텍처 </div>

```mermaid
flowchart TD

%% 🧱 시뮬레이터 입력
subgraph Sim_Screen ["🧱 시뮬레이터 입력"]
    SimInput[🖼 이미지 데이터 수집]
end

%% 🧠 MCP 서버 구성
subgraph MCP ["🧠 MCP 서버 "]

    subgraph MCP_Model ["📦 모델"]
        Detect[🔍 객체 탐지 - YOLOv8]
        Threat[⚠️ 위협 분석 - CNN 기반]
        Track[📍 객체 추적 - DeepSORT / Kalman]
        Decision[🎯 우선순위 판단 로직]
    end

end

%% 🌐 백엔드 및 사용자 인터페이스
APIConn[🔗 FastAPI 기반 통신 모듈]

subgraph User_UI ["🖥 실시간 대시보드"]
    Dashboard[📊 UI 시각화 패널]
end

%% 🔗 연결 흐름
SimInput --> Detect
SimInput --> Threat
Detect --> Track
Track --> Threat
Threat --> Decision
Decision --> APIConn
APIConn --> Dashboard

%% 🎨 스타일 정의
classDef inputStyle fill:#F0F8FF,stroke:#4682B4,stroke-width:2px;
classDef modelStyle fill:#E6F7FF,stroke:#1E90FF,stroke-width:2px;
classDef apiStyle fill:#FFFACD,stroke:#FF8C00,stroke-width:2px;
classDef uiStyle fill:#FDF5E6,stroke:#DAA520,stroke-width:2px;

class SimInput inputStyle;
class Detect,Threat modelStyle;
class Track contextStyle;
class Decision protocolStyle;
class APIConn apiStyle;
class Dashboard uiStyle;

style Sim_Screen fill:#F0F8FF,stroke:#4682B4,stroke-width:2px;
style MCP_Model fill:#E6F7FF,stroke:#1E90FF,stroke-width:2px;
style MCP_Context fill:#FFF5E5,stroke:#FFA500,stroke-width:2px;
style MCP_Protocol fill:#F0FFF0,stroke:#2E8B57,stroke-width:2px;
style MCP fill:#F5F5FF,stroke:#6C63FF,stroke-width:2px;
style User_UI fill:#FDF5E6,stroke:#DAA520,stroke-width:2px;

```
