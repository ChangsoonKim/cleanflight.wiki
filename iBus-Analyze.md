### iBUS Protocol

* iBus는 32 bye로 이루어진 serial protocol
* 최대 14개 채널에 대한 데이터를 보낼 수 있다.
* Clean Flight에서는 10채널까지 현재 서포트하고 있음
  * FS-IA4B
  * FS-IA6B
  * FS-IA10
  * FS-IA10B 
* 500 micro sec안에 모든 데이터가 전송이 되어야 한다.
* Channels are always specified in the same order, regardless of your channel mapping.
  * Roll is 0
  * Pitch is 1
  * Yaw is 2
  * Throttle is 3.
  * Aux channels are 4 onwards.

| Index | 43217(2.4G)  | description |
|------|--------------|----|
| 0    | 0x20       |  Sync byte   |
| 1    | 0x40      | Check byte(다른값이 들어가도 문제는 안될것 같음)  | 
| 2..3   | 0x0000 | Ch1에 대한 little endian value   |
| 4..5    | 0x0000 | Ch2에 대한 little endian value   |
| ....    | ... |  ...  |
| 30..31    | 0xFFFF |  Checksum  |

### iBUS Protocol을 이용하기 위한 사전작업

* Clean flights
* Setup 에서 Port 설정
![](https://cdn.channel.io/file/5919bb79bbfed51e-45c25378758af1be9c074200663f7173)
* Configuration에서 iBus를 사용한다고 설정이 필요
![](https://cdn.channel.io/file/5919bbf7581fe26c-bc72f37830190a4064d80760a1c85369)
* Arm 설정 (시동을 거는것을 의미)
![](https://cdn.channel.io/file/5919bc7caa4ef227-7471b7209b04b28c30266ce23e33fd2d)
> 시동을 걸기위해서는 먼저 자이로센서가 켈리브레이션이 되어야 하고 드론이 평지에 있어야지만 정상적으로 Arming이 된다.

```c
// rc_controls.h
각 채널에 대한 정보가 나와있음
```

### Source 상에서 iBus 동작 확인 

#### Initialize 하는 부분
```c
// src/main/rx/rx.c
bool serialRxInit(const rxConfig_t *rxConfig, rxRuntimeConfig_t *rxRuntimeConfig) {

...

#ifdef USE_SERIALRX_IBUS
    case SERIALRX_IBUS:
        enabled = ibusInit(rxConfig, rxRuntimeConfig);
        break;
#endif

...

// src/main/rx/ibus.c
bool ibusInit(const rxConfig_t *rxConfig, rxRuntimeConfig_t *rxRuntimeConfig) {

...

serialPort_t *ibusPort = openSerialPort(portConfig->identifier,
        FUNCTION_RX_SERIAL,
        ibusDataReceive,
        IBUS_BAUDRATE,
        portShared ? MODE_RXTX : MODE_RX,
        // SERIAL_NOT_INVERTED | (rxConfig->halfDuplex || portShared ? SERIAL_BIDIR : 0) 실제 컴퓨터와 연결해서 테스트 하기 위해서 Option을 바꿔서 처리했음
        SERIAL_NOT_INVERTED
        );
}

...

}
```

#### Rx Data Recieved 하는 부분
```c
// src/main/rx/ibus.c
static void ibusDataReceive(uint16_t c);
```


#### Checksum 확인하는 부분
```c
// isChecksumOkIa6b 기준
// src/main/telemetry/ibus_shared.c
static uint16_t calculateChecksum(const uint8_t *ibusPacket, size_t packetLength)
{
    uint16_t checksum = 0xFFFF;
    for (size_t i = 0; i < packetLength - IBUS_CHECKSUM_SIZE; i++) {
        checksum -= ibusPacket[i];
    }

    return checksum;
}

```

#### RC Channel define
```c
// src/main/fc/fc_controls.h
typedef enum rc_alias {
    ROLL = 0,
    PITCH,
    YAW,
    THROTTLE,
    AUX1,
    AUX2,
    AUX3,
    AUX4,
    AUX5,
    AUX6,
    AUX7,
    AUX8
} rc_alias_e;

```

#### Data Update Processm

> 실제 데이터가 전달되는 순서
```
iBus -> rcRaw -> rcData -? motor
                        -> rcCommand
```

```c
// main/fc/fc_core.c
void processRx(timeUs_t currentTimeUs) {
  
  calculateRxChannelsAndUpdateFailsafe(currentTimeUs);
    // 실제 controller에서 rcRaw Data로 옮기는 역활을 함
    readRxChannelsApplyRanges();
    // 실제 rcRaw -> rc Data로 옮김
    // PWM, PPM방식이 아니면 DataDriven형식의 데이터 전송이라고 본다.
    detectAndApplySignalLossBehaviour();
}

```


#### Todo

* rcData -> motor로 어떻게 전달해야 하는지에 대해서 찾아봐야함
* Mixer를 통해서 어떻게 값이 결정되는지 알면 좋을듯

