
# <div align=center> 시스템 아키텍처 </div>

```mermaid
flowchart TD
    %% 입력
    A[🎥 Unity Camera Input] --> B[🧠 MCP: Object Detection (YOLOv8/v12)]
    
    %% MCP 구성
    B --> C[⚠️ MCP: Threat Analyzer (Angle-Based CNN)]
    C --> D[📍 MCP: Object Tracker (DeepSORT / Kalman)]
    D --> E[🔁 MCP: Decision Logic (Priority Queue)]

    %% 외부 통신
    E --> F[🚀 FastAPI Backend]
    F --> G[📊 Web Dashboard (HTML/JS)]
    F --> H[🎮 Unity Simulation Feedback]

    %% 보조 흐름
    G -->|Control Input| F
    H -->|Camera + Orientation| A
```
