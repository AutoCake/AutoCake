# AutoCake: 하드웨어 설계 명세서 (HW Design Specification)

본 문서는 AutoCake 기계의 물리적 동작과 제어를 담당하는 하드웨어(H/W) 요구사항, 유스케이스, 그리고 상세 시퀀스 다이어그램을 정의합니다.

## 1. 하드웨어 요구사항 명세서 (HW Requirement Specification)

### 1.1 기능적 요구사항 (Functional Requirements)
- **REQ-HW-001 (재고 보관):** 기계는 내부 온도 0~4℃를 상시 유지하는 '냉장 존(Storage Matrix)'을 구비해야 하며, 최소 30개 이상의 케이크 시트를 적재할 수 있어야 한다.
- **REQ-HW-002 (이송 메커니즘):** Z축 수직 이동 엘리베이터와 미니 컨베이어 벨트를 이용하여 냉장존 ↔ 상온 작업존 ↔ 라커존 간 케이크를 이송해야 하며, 각 구역의 단차를 극복하는 플렉서블 브릿지 롤러가 있어야 한다.
- **REQ-HW-003 (온도 격벽):** 냉장 존과 상온 작업 존 사이에는 이송 시에만 개방되는 S/W 제어 기반 '자동 슬라이딩 단열 격벽'이 존재해야 한다.
- **REQ-HW-004 (고정 및 회전):** 작업대의 클램핑 바(Clamping Bar)는 종이 재질 바닥 판의 가벼운 특성을 고려하여, 고마찰 고무 패드가 달린 암(Arm)으로 판의 측면을 강력하게 압박 고정해야 한다. 스테퍼 모터 기반의 회전판(Turntable)은 지정된 RPM으로 정밀 회전해야 한다.

### 1.3 표준 캐리어 플레이트 규격 (Standard Plate Spec)
기계적 호환성과 이송 안정성을 위해 다음 규격을 표준으로 정의합니다.
- **재질:** 일반 케이크용 두꺼운 종이 판 (기성품 활용).
- **형태:** 정사각형 (Square) 권장 (이송 직진성 확보 목적).
- **규격:** 180mm x 180mm (1호 케이크 기준, 오차범위 ±1mm).
- **특징:** 하단면은 컨베이어 벨트와의 슬립(Slip) 방지를 위해 코팅이 최소화된 재질 권장.

- **REQ-HW-005 (비전 보정):** 천장 고정형 비전 카메라는 안착된 케이크의 중심점 오차(X, Y)와 윗면 높이(Z)를 1mm 이하의 오차로 스캔하여 PLC로 전달해야 한다.
- **REQ-HW-006 (베이스 아이싱):** 대용량(1000ml) 스테인리스 실린더와 고장력 볼스크류 모터 조합으로 균일한 압력의 크림을 'ㄱ'자형 와이드 슬릿 노즐을 통해 토출해야 하며, 고정 스패출러로 윗면/옆면을 동시 평탄화해야 한다.
- **REQ-HW-007 (데코레이션 압출):** 3축 직교 로봇(CNC)에 장착된 다중 스테인리스 실린더 헤드는 개별 리니어 모터로 제어되며, 역회전(Retraction)을 통해 크림 맺힘과 흘림을 방지해야 한다.
- **REQ-HW-008 (자동 세척 및 퍼징):** 아이싱 스패출러는 회전 시 실리콘 스크래퍼로 자동 세척되어야 하며, 데코레이션 노즐은 작업 직전 '퍼징(Purging) 스테이션'에서 공기 방울을 제거한 후 물리적 스폰지로 닦아내는 시퀀스를 수행해야 한다.
- **REQ-HW-010 (시트 중심 보정):** 비전 카메라는 바닥 판의 위치와 별개로, 실제 빵(시트)의 외곽선을 인식하여 아이싱 및 데코레이션의 기준 영점(Center)을 실시간으로 재설정해야 한다.
- **REQ-HW-011 (실린더 항온 유지):** 모든 압출 실린더에는 펠티어 소자 또는 히팅 라인이 포함된 서멀 재킷이 장착되어야 하며, S/W는 크림의 최적 압출 온도(예: 22℃±1℃)를 상시 유지 제어해야 한다.
- **REQ-HW-012 (식용 에어브러시 시스템):** 배경 그라데이션 및 면 채우기를 위해 소형 컴프레셔와 연동된 식용 색소 분사 유닛이 탑재되어야 하며, 로봇 팔의 이동 속도와 공압 밸브의 개폐를 0.1초 단위로 정밀 동기화해야 한다.
- **REQ-HW-013 (고볼륨 가변 노즐):** 입체적 장식(Bordering)을 위해 5mm 이상의 대구경 별 깍지/원형 깍지를 지원해야 하며, 리니어 모터의 급가속/급정거 제어를 통해 '빵실한' 질감을 구현해야 한다.
- **REQ-HW-014 (옆면 레터링 시스템):** 케이크 옆면(측면)에 글씨를 쓰기 위해 노즐의 각도를 0도에서 90도로 자동 틸팅(Tilt)하는 4축 제어 기능이 탑재되어야 하며, 회전판의 회전 속도와 정밀하게 동기화되어야 한다. 특히, 케이크의 편심(Wobble)을 보상하기 위해 기계적 추적 휠(Follower Wheel) 또는 초정밀 거리 보정 알고리즘이 적용되어야 한다.
- **REQ-HW-015 (기계적 강제 정렬):** 이송 중 발생할 수 있는 판의 뒤틀림을 방지하기 위해, 모든 컨베이어 진입로에 V자형 가이드(Funnel Guide)를 설치하여 물리적으로 판의 중심을 강제 정렬해야 한다.
- **REQ-HW-016 (실시간 거리 측정 센서):** 아이싱 및 데코 헤드에 ToF(Time-of-Flight) 레이저 거리 센서를 탑재하여, 빵의 실제 높이와 측면 반지름을 0.1mm 단위로 실시간 스캔 및 보정해야 한다.

### 1.2 비기능적 요구사항 (Non-Functional Requirements)
- **NFR-HW-001 (공간 효율성):** 기계의 전체 크기는 3평 초소형 매장에 설치 가능하도록 컴팩트하게 설계되어야 한다 (예: W 1500 x D 1000 x H 2000 mm 이하).
- **NFR-HW-002 (유지보수성):** 크림이 닿는 스테인리스 실린더 헤드와 스패출러는 점주가 별도의 공구 없이 1분 이내에 원터치로 탈부착 가능해야 하며, 열탕 소독이 용이한 구조여야 시판을 고려할 수 있다.
- **NFR-HW-003 (안정성/Fail-safe):** 정전이나 비상 정지 시 무거운 엘리베이터 및 Z축 압출 헤드가 추락하지 않도록 브레이크 모터 또는 기계적 락(Lock) 장치가 필수적으로 적용되어야 한다.

---

## 2. 하드웨어 유스케이스 다이어그램 (HW Use Case)
각 액터(Actor)가 하드웨어 시스템과 상호작용하는 물리적 흐름을 정의합니다.

```mermaid
flowchart LR
    Admin([점주 Admin])
    Server([S/W 서버])
    Customer([고객 Customer])

    subgraph AutoCake Machine "하드웨어 장비 (H/W 제어계)"
        UC1(시트/실린더 적재 및 Homing)
        UC2(온도 유지 및 자동 격벽 개폐)
        UC3(케이크 이송: 엘리베이터+벨트)
        UC4(비전 카메라 영점 보정)
        UC5(아이싱 및 스패출러 다듬기)
        UC6(다중 노즐 레터링/데코레이션)
        UC7(스마트 라커 적재 및 센서 감지)
        UC8(스마트 라커 도어 개방)
        UC9(물리적 와이퍼/스크래퍼 자동 세척)
    end

    Admin --> UC1
    Server --> UC2
    Server --> UC3
    Server --> UC4
    Server --> UC5
    Server --> UC6
    Server --> UC7
    Server --> UC9
    Customer --> UC8
    UC8 -. 핀번호 검증 .-> UC7
```

---

## 3. 하드웨어 시퀀스 다이어그램 (HW Sequence Diagram)
서버의 명령을 받은 PLC(기계 제어기)가 모터, 센서, 로봇 팔을 움직여 케이크를 완성하고 라커에 넣기까지의 초정밀 하드웨어 제어 흐름입니다.

```mermaid
sequenceDiagram
    autonumber
    participant Server as S/W Server (MQTT)
    participant PLC as Machine Controller (PLC)
    participant Lift as Elevator & Belt (이송부)
    participant Vision as Vision Camera (센서부)
    participant Turntable as Turntable & Clamp (작업대)
    participant Extruder as Icing & Deco Extruders (압출부)
    participant Locker as Smart Locker (보관부)

    Server->>PLC: START_JOB (Order ID, Matrix B-3, Locker 3)
    PLC-->>Server: ACK (Status: BUSY)
    
    rect rgb(240, 248, 255)
        Note over PLC, Lift: 1. 이송 및 고정 페이즈 (Transfer & Clamp)
        PLC->>Lift: Move Z-axis to B-3 & Open Bulkhead
        Lift-->>PLC: Reached B-3
        PLC->>Lift: Run Belt Forward (Retrieve Cake)
        Lift-->>PLC: Cake Loaded on Elevator
        PLC->>Lift: Move Z-axis to Stage
        PLC->>Lift: Run Belt Forward (Push to Turntable)
        PLC->>Turntable: Activate Clamping Bar
        Turntable-->>PLC: Cake Clamped securely
    end

    rect rgb(255, 240, 245)
        Note over PLC, Extruder: 2. 비전 보정 및 아이싱 페이즈 (Icing)
        PLC->>Vision: Capture Image (Pre-icing)
        Vision-->>PLC: Cake Center Offset (X,Y) & Height (Z)
        PLC->>Extruder: Lower Icing Cylinder (Z-axis)
        PLC->>Turntable: Rotate Constant Speed (Stepper)
        PLC->>Extruder: Extrude Icing Cream (Ball Screw)
        PLC->>Turntable: Activate Spatula & Scrape Excess
        Turntable-->>PLC: Icing Complete
        PLC->>Vision: Re-capture (Post-icing Z-height for Deco)
    end

    rect rgb(240, 255, 240)
        Note over PLC, Extruder: 3. 데코레이션 및 세척 페이즈 (Decoration)
        PLC->>Extruder: Start Deco (Color 1) based on Vector Path
        Extruder->>Extruder: Extrude & Retract (Anti-droozing)
        PLC->>Extruder: Move to Sponge & Wipe Nozzle
        PLC->>Extruder: Start Deco (Color 2)
        Extruder->>Extruder: Extrude & Retract
        PLC->>Extruder: Wipe Nozzle
        Extruder-->>PLC: Decoration Complete
    end

    rect rgb(255, 250, 240)
        Note over PLC, Locker: 4. 라커 적재 페이즈 (Locker Loading)
        PLC->>Turntable: Release Clamping Bar
        PLC->>Lift: Run Belt Reverse (Retrieve from Turntable)
        PLC->>Lift: Move Z-axis to Locker 3
        PLC->>Locker: Check IR Sensor (Ensure Locker is Empty)
        Locker-->>PLC: Locker Empty Confirmed
        PLC->>Lift: Run Belt Forward (Push to Locker 3)
        PLC->>Locker: Lock Door & Verify Object with Sensor
        Locker-->>PLC: Object Detected & Door Locked
    end

    PLC->>Server: JOB_DONE (Locker 3 Loaded)
    Server-->>PLC: ACK
```