# AutoCake: 프론트엔드 에디터 및 AI 변환 로직 명세서 (Frontend Editor & AI Spec)

본 문서는 AutoCake의 핵심 고객 경험(UX)인 웹 기반 커스텀 케이크 에디터의 아키텍처와, 사용자의 디자인을 기계가 인식할 수 있는 벡터(Vector) 데이터로 변환하는 과정을 상세히 정의합니다.

## 1. 프론트엔드 에디터 아키텍처 (Frontend Editor Architecture)

### 1.1. 기술 스택
- **Core Framework:** React.js + TypeScript
- **Canvas Library:** `Fabric.js`. 객체 기반 조작 및 벡터 데이터(JSON/SVG) 추출 강점.
- **Scale Mapping:** 1호 케이크(지름 15cm) = 1500px 캔버스. (1mm : 10px)

### 1.2. 에디터 주요 기능
- **텍스트:** 기계가 그릴 수 있는 단선 폰트(Single-line font) 3~5종 고정 제공.
- **드로잉:** 실제 노즐 굵기(2mm)를 반영한 Pencil Brush 지원.
- **색상 팔레트:** 기계에 장착된 실제 실린더 색상(예: BLACK, RED, BLUE)만 선택 가능하게 제한.
- **AI 추천:** OpenAI DALL-E 3 연동. 단순한 선화(Line Art) 형태의 도안 생성 유도 프롬프트 엔지니어링 적용.

---

## 2. 벡터화 및 기계어 변환 로직 (Vectorization)

### 2.1 1차 변환 (Frontend)
- `canvas.toJSON()`을 통해 캔버스 위의 모든 객체 좌표와 속성을 추출하여 백엔드로 전송.

### 2.2 2차 변환: 이미지 단순화 (Backend)
- 사용자가 업로드하거나 AI가 생성한 비트맵 이미지(PNG/JPG)는 OpenCV 기반의 Edge Detection을 거쳐 벡터 경로(SVG Path)로 변환.

### 2.3 3차 변환: G-code 컴파일 (Backend)
- 추출된 벡터 경로를 기계의 3축(X, Y, Z) 및 압출(E) 명령으로 변환.
- **Retraction:** 각 선 그리기가 끝날 때마다 피스톤을 미세하게 역회전시켜 크림 맺힘을 방지하는 코드 자동 삽입.
- **TSP Optimization:** 로봇 팔의 이동 동선을 최단 거리로 재배치하여 제조 시간 단축.

---

## 3. 최종 저장 및 전송
- 컴파일된 G-code 파일을 S3에 업로드하고, 예약된 픽업 15분 전 기계 컨트롤러로 전송하여 작업을 개시함.
