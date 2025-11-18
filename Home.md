sequenceDiagram
    participant User
    participant Frontend
    participant API_Gateway
    participant Service_A
    User->>Frontend: 點擊登入
    Frontend->>API_Gateway: 發送登入請求 (Token)
    API_Gateway->>Service_A: 驗證使用者
    Service_A-->>API_Gateway: 驗證成功
    API_Gateway-->>Frontend: 登入成功訊息