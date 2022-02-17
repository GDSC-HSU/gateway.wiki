Here are some tips for you guys went setting up your local development

### FACT
**Our app has a complex system between hardware and software divisions.**

1. Mobile division
#### 2. IoT division

Flutter application as an testing suite for IoT BLE is hard-complex to develop. 

I suggest using [LightBlue® — Bluetooth Low Energy] [IOS](https://apps.apple.com/us/app/lightblue/id557428110) | [Android](https://play.google.com/store/apps/details?id=com.punchthrough.lightblueexplorer&hl=vi&gl=US)

We're using a custom BLE GATT profile which means the UUID will be hard to look at but you guys can base on our documentation [here](https://github.com/GDSC-HSU/gateway-devices.git) where we define our BLE GATT services, characteristics. 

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