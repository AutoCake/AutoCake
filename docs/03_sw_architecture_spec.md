# AutoCake: 소프트웨어 아키텍처 및 API/DB 명세서 (SW Architecture Spec)

본 문서는 AutoCake의 클라우드 백엔드, 프론트엔드(웹앱), 그리고 기계(IoT)를 연결하는 소프트웨어 아키텍처, 데이터베이스(DB) 모델링, 그리고 REST API 및 MQTT 통신 규격을 상세히 정의합니다.

## 1. 시스템 아키텍처 개요 (System Architecture)
1인 개발 및 운영 최적화를 위해 클라우드 기반의 서버리스(Serverless) 혹은 매니지드 서비스 위주로 구성합니다.

- **Frontend (Web/Mobile):** React.js (TypeScript) + Vite, TailwindCSS, Fabric.js(에디터)
- **Backend (API Server):** Node.js (NestJS 또는 Express) + TypeScript
- **Database (RDBMS):** PostgreSQL (AWS RDS 또는 Supabase)
- **Message Broker (IoT):** AWS IoT Core (MQTT) 또는 Mosquitto (EC2/VPS)
- **Storage:** AWS S3 (생성된 이미지, G-code 등 파일 보관)
- **AI/External API:** OpenAI API (DALL-E 3), 카카오 알림톡 API, PG(결제)사 API

---

## 2. 데이터베이스 스키마 상세 (DB Schema & ERD)

### 2.1. `Users` 테이블 (고객 및 관리자)
- `id` (UUID, Primary Key): 고유 식별자.
- `phone_number` (VARCHAR, Unique): 로그인 및 알림톡 발송용.
- `role` (ENUM: 'CUSTOMER', 'ADMIN'): 권한 구분.
- `created_at` (TIMESTAMP): 가입 일시.

### 2.2. `Orders` 테이블 (주문 메인)
- `id` (VARCHAR, PK): 주문번호 (예: 'ORD-20260423-ABCD').
- `user_id` (UUID, FK -> Users.id).
- `design_image_url` (VARCHAR): 완성된 렌더링 이미지(PNG) S3 링크.
- `design_vector_url` (VARCHAR): 기계 제어용 G-code S3 링크.
- `pickup_time` (TIMESTAMP): 예약 시간.
- `status` (ENUM: 'PENDING', 'PAID', 'QUEUED', 'MANUFACTURING', 'READY_FOR_PICKUP', 'COMPLETED', 'ERROR').
- `locker_id` (INT, Nullable): 배정된 라커 번호.

### 2.3. `Storage_Matrix` 테이블 (시트 재고)
- `id` (VARCHAR, PK): 보관함 위치 (예: 'A-01').
- `status` (ENUM: 'EMPTY', 'OCCUPIED', 'EXPIRED', 'LOCKED').
- `stocked_at` (TIMESTAMP): 입고 일시.
- `expires_at` (TIMESTAMP): 유통기한 (입고 + 72h).

### 2.4. `Cylinders` 테이블 (크림 실린더)
- `id` (UUID, PK): 실린더 ID.
- `slot_index` (INT): 다중 헤드 장착 위치 (1~4).
- `color_code` (VARCHAR): 'WHITE', 'BLACK', 'RED' 등.
- `remaining_g` (INT): S/W 예측 잔량(g).
- `expires_at` (TIMESTAMP): 유통기한.

### 2.5. `Lockers` 테이블 (스마트 보관함)
- `id` (INT, PK): 라커 번호.
- `status` (ENUM: 'EMPTY', 'OCCUPIED', 'ERROR').
- `current_order_id` (VARCHAR, FK -> Orders.id, Nullable).
- `pin_code` (VARCHAR(4), Nullable): 고객 수령용 비밀번호.

---

## 3. 통신 규격 (Communication Protocol)

### 3.1 MQTT Payload (서버 -> 기계 작업 지시)
Topic: `autocake/machine/machine_001/cmd`
```json
{
  "action": "START_JOB",
  "order_id": "ORD-260423-001",
  "storage_source": "B-3",
  "locker_target": 3,
  "tasks": [
    { "type": "icing", "thickness_mm": 2 },
    { "type": "decoration", "gcode_url": "https://s3.../ORD-260423-001.gcode" }
  ]
}
```

### 3.2 REST API (핵심 엔드포인트)
- `POST /api/orders`: 디자인 데이터 및 예약 시간 전송.
- `GET /api/inventory/available-slots`: 예약 가능 시간대 계산 결과 반환.
- `POST /api/admin/inventory/restock`: 신규 실린더/시트 입고 등록.

---

## 4. 백엔드 핵심 내부 로직 (Core Logic)
- **Vectorizer Service (AI/에디터 -> 기계어 변환):**
  - **제조 시뮬레이션:** 변환 과정에서 총 경로 길이와 노즐 교체 횟수를 계산하여 예상 제조 시간을 프론트엔드로 즉시 반환. 임계값(20분) 초과 시 생성 제한.
  - **옆면 변환 (Cylindrical Mapping):** 4축 동기화 G-code 생성 로직 포함.
- **Manufacturing Scheduler (지능형 제조 스케줄러):** 
  - **상태 영속성 (Persistence):** 기계가 현재 몇 번째 좌표를 그리고 있는지 실시간으로 DB에 기록. 에러/정전 후 재부팅 시 마지막 성공 지점부터 이어 그리기(Resume) 옵션 제공.
- **Expiration Monitor:** 1시간 주기 재고 유통기한 체크 및 관리자 경고 푸시.
