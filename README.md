# Kimi (kimi26yg)

**하드웨어부터 웹·로컬 AI 시스템까지 다루는 개발자**

- **SW 개발 실무 (7개월):** IDKU Lab 계약직 서비스 개발자 (`2026.06 ~ 2026.12`, 2인 팀 웹 2종 및 AI·PDF 백오피스 구축)
- **이전 기술 경력 (2년 2개월):** (주)컨트롤앤 방송 기술 엔지니어 (`2023.04 ~ 2025.05`, 실시간 송출·장애 대응 · 디지털 믹서 도입 및 운영 · 2년 연속 우수사원)
- **학력·교육:** 컴퓨터공학 학사 (`2026.08`, 학점은행제) · Intel KDT AI 과정 930시간 우수 수료 (상위 10% 이내)
- **연락처·링크:** [kimi26yg@gmail.com](mailto:kimi26yg@gmail.com) · [Velog](https://velog.io/@kimi26yg/posts) · [NVIDIA/TensorRT #4905 제보](https://github.com/NVIDIA/TensorRT/issues/4905#issuecomment-7860702542)

> 최신 프로젝트 상당수가 회사 규정 또는 개인 홈 인프라 보안상 Private 저장소로 운영되고 있습니다. 공개 가능한 핵심 코드([dito](https://github.com/kimi26yg/dito), [ascamera-hp60c-ldpreload-fix](https://github.com/kimi26yg/ascamera-hp60c-ldpreload-fix), [Garim](https://github.com/kimi26yg/Garim))와 검증된 구조·계측 결과만 아래에 정리합니다.

---

## Selected Projects

### 1. Marritto · 3노드 분산 가정용 자율 로봇 `(Private · 1인 · 2026.04 ~ 진행 중)`
- **공개 패치 코드:** [kimi26yg/ascamera-hp60c-ldpreload-fix](https://github.com/kimi26yg/ascamera-hp60c-ldpreload-fix) — 비공개 벤더 Depth SDK(`libAngstrongCameraSdk.so`) ARM64 `objdump`/`gdb` 분석 및 `LD_PRELOAD` 심볼 인터포저 2종 (`0Hz` 복구 + RGB `640×480` 유지하면서 Depth `160×120` 분리로 CPU `~40~45% → ~16.1%`, 벽 거리 `1328~1331mm` 유지)
- **하드웨어 개조 & 분산 구조:** ROSMASTER M1 기반 Depth 카메라 1축 서보 틸트(`-50° ~ +40°`)·포고핀·이케아 서랍 스테이션 제작. Mac mini(추론) · Jetson Orin Nano(ROS 2 Jazzy 제어) · 2015 맥북 Ubuntu(Home Assistant/운영) 3노드 Tailscale 분리.
- **로컬 LLM 서빙 C++ 수정 (`oMLX v0.8.8` + `Splash 1.9.1`):** 단위 테스트(`585/585`)가 놓친 `main.mm` Rolling LRU CLI 누락과 `Engine.cpp` SSD 캐시 크래시를 `git blame`으로 수정(`586/586` PASS, 핫픽스 후 누적 `1,128건` 실사용 크래시·초기화 0건). 실운영 3자 비교로 `--decode-share 1.0` 채택(`n=539`, 캐시 적중 `81.0%`, TTFT p50 `0.44s`/p95 `4.76s`, Decode p50 `59.4 tok/s`).
- **영상 파이프라인 & 플랫폼 복구:** PGID 프로세스 격리로 ROS 2 프레임 역전 `100회 → 0회`. JetPack `6.2 → 7.2.2` 클린 업그레이드 및 `NVIDIA/TensorRT#4905` 영패딩(86.6%) 업스트림 이슈 제보(`VmRSS -437.5 MiB`).
- **검증 경계:** Phase 1 `brain_dead` 수동 제어 유지(`PR #49/#50`)는 실기 검증 완료; Nav2 `/cmd_vel` 우회(`P0-02`) 및 STM32 타임아웃(`P0-08`)은 Draft `PR #177`로 지그 실기 시험 대기 중.

### 2. IDKU Lab · 웹 서비스 2종 & AI·PDF 백오피스 `(Company Private · 2인 팀 · 2026.06 ~ 2026.12)`
- **배포 서비스:** [lancabletrip.com](https://lancabletrip.com) (여행 영상·지도 탐색 SaaS) · [decodedive.com](https://decodedive.com) (다이빙 포인트 탐색)
- **백오피스 독립 분리 (`ADR-0026`) & 자동화:** Cloudflare Workers 본체와 충돌하던 운영 도구를 `lancabletrip-backoffice`로 분리. Python AI 장소 추출, `level-2` GeoJSON 폴리곤 오매칭 방어, `neon-http` `db.batch()` 6경로 전환, Headless Chrome PDF 3종 공통 코어 통일.
- **성능 · DB 정합성:** LancableTrip Cold Load 6단계 A/B 프로파일링(로컬 프로덕션 Lighthouse Desktop `84.5 → 100`, Mobile `53.0 → 90.0`, 전송량 `-83%`) 및 `CASCADE` 배제 6개 층 안전 제거(`-28,650줄`, `v1.7.1` `603/603` PASS). DecodeDive PostgreSQL Soft Delete·RLS 16경로 분리 및 로컬 DB 리셋 계약 테스트 `21 → 62건`.

### 3. Meetory · 음성 기록 · Android 음성 IME · 기억 통합 `(Private · 1인 · 2026.06 ~ 진행 중)`
- **공개 오픈소스 클라이언트 ([kimi26yg/dito](https://github.com/kimi26yg/dito), Public · MIT):** Meetory 내부 통합판과 별개로 직관적인 macOS 음성 받아쓰기·클립보드 메타프롬프트 동작만 분리해 OpenAI·Groq·Ollama 등 BYO STT/LLM 오픈소스로 공개. CoreAudio `ctypes` USB 마이크 핫플러그·폴백, C `dlopen` 번들 런처(`launcher.c`), Swift/AppKit 플로팅 HUD(`hud.swift`), macOS CI(`unittest` 28건 + 네이티브 빌드) 통과.
- **과설계 임베딩 RAG 폐기 & 재설계 (`ADR #7~#10`):** 기존 `meeting-memory`(43건·115만 자, `0.6B` 임베딩·3,947청크·질문당 4~6회 직렬 LLM, mock 계약 `203/203`)가 실사용에서 느리고 대화 맥락을 깨뜨림을 확인. 벡터 검색을 걷어내고 **SQLite FTS5 + `entities.json` 단일 사전 → Mac mini 로컬 사서(`POST /distill` 1회 압축) → MCP 4도구(`meetory_mcp.py`)**로 통합.
- **3층 무상태 워커 & 멀티 클라이언트:** Ubuntu 중앙 SSOT(`space`/`status` 격리, `transcript.raw.txt` 보존) + Mac mini 비동기 워커(`202`/폴링/`/ack` 3시간 회의 대응) + macOS Swift 앱 + Galaxy Kotlin 음성 IME. 통합 Step 1~2 완료(CI `unittest` 13파일 66메서드 PASS), Step 3(앱 Ask UI)·Step 4 진행 중.

### 4. RunCoach · 규칙 엔진 + 로컬 LLM 러닝 코치 `(Private · 1인 · 2026.09 ~ 2026.12)`
- Apple HealthKit 증분 동기화 + Python 결정론적 코칭 규칙(`compile_plan` 사전 검증) + Mac mini `oMLX` 분산 구성.
- 무손실 표 인코딩(`Stage 3A`)으로 입력 토큰 `-28.95%`(라운드트립 PASS). 수동 감사로 3건의 의미 오류를 확인해 자동 생성은 기본 `OFF`로 유지.

### 5. Intel KDT Team Projects `(2025.11 ~ 2026.05 · 930시간 · 상위 10% 우수 수료)`
- **[Garim-Eye](https://github.com/kimi26yg/Garim) (Public):** WebRTC 영상통화 iOS 네이티브 Swift Video Sink + CoreML `Int8` + FFT 하이브리드 딥페이크 탐지 (`n=1,151`, Keras `90.36%` → Int8 `88.97%`).
- **SuperWindSurfer (Private, 64/64 PR):** FastAPI + LangGraph 4-그래프 격리, OAuth/Webhook/Gmail 토큰 폭증 방어, 76항목 보안 감사 12건 수정.
- **Free-b (Private, 95커밋 + 팀 앱 7 PR):** NestJS/Prisma/PostgreSQL 백엔드 주도 및 팀원 React Native 레포 API·인증 계약 정렬.

---

## Tech Stack

| 구분 | 기술 |
|---|---|
| **Systems / Robotics / Edge** | Python · Ubuntu Linux (`systemd`/`udev`) · ROS 2 Jazzy · Nav2 · Jetson Orin Nano · TensorRT 11.4 · `oMLX`/`Splash` (C++) · `gdb`/`LD_PRELOAD` · `py-spy` · CoreML Int8 |
| **Web / Backend / AI Service** | TypeScript · Next.js 16 · FastAPI · NestJS · PostgreSQL (Neon · Supabase · RLS · Drizzle · Prisma) · SQLite FTS5 · LangGraph · MCP · Headless Chrome PDF |
| **Infra / Certs** | Tailscale VPN · Cloudflare Workers · Docker · GitHub Actions · 네트워크관리사 2급 · SQLD · ADsP · TOEIC 825 |
