Here are some tips for you guys went setting up your local development

#### FACT
**Our app has a complex system between hardware and software divisions.**

1. Mobile division

```mermaid
sequenceDiagram
    participant IoT
    participant Mobile
    
    rect rgb(100, 159, 100)
    IoT->>Mobile:devlopemnt_enviorment
    alt is_ble
        Note over IoT,Mobile:real hardware mobile
    else
        Note over IoT,Mobile:mobile emulator for UI
    end
    end
```