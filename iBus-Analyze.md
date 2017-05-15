### iBUS Protocol

* iBus는 32 bye로 이루어진 serial protocol
* 최대 14개 채널에 대한 데이터를 보낼 수 있다.
* 500 micro sec안에 모든 데이터가 전송이 되어야 한다.

| Index | 43217(2.4G)  | description |
|------|--------------|----|
| 0    | 0x20       |  Sync byte   |
| 1    | 0x40      | Check byte(다른값이 들어가도 문제는 안될것 같음)  | 
| 2..3   | 0x0000 | Ch1에 대한 little endian value   |
| 4..5    | 0x0000 | Ch2에 대한 little endian value   |
| ....    | ... |  ...  |
| 30..31    | 0xFFFF |  Checksum  |

### iBUS Protocol을 이용하기 위한 사전작업

> 추후 이미지 넣기

* Clean flights
* Setup 에서 Port 설정
* Configuration에서 iBus를 사용한다고 설정이 필요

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