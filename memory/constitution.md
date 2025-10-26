# Project Constitution: SECS/GEM Equipment Control Software

## Purpose
이 프로젝트는 SECS/GEM 기반 반도체 장비 제어 소프트웨어의 동작 원리를 학습하기 위한 시뮬레이션 환경을 구축하는 것을 목표로 한다.
실제 반도체 장비 없이도 장비(Equipment) ↔ 호스트(Host) 간 제어/상태 보고 루프를 재현한다.

## Safety / Scope
- 이 프로젝트는 실제 장비를 제어하지 않는다. 모든 동작은 소프트웨어 시뮬레이터 내부에서만 이루어진다.
- 가스, 플라즈마, 진공, 전압 등 실제 공정 위험 신호는 다루지 않는다.
- StartRecipe / Abort / ResetAlarm 등은 상태머신 전이만 시뮬레이션한다.

## Traceability
- Host ↔ Equipment 간 오가는 모든 명령, 이벤트, 알람 보고는 타임스탬프와 함께 로그로 남긴다.
- Alarm 상태에서 허용되지 않는 명령(예: StartRecipe 시도)은 거부하고, 그 사실 자체를 로그로 기록한다.
- “왜 장비가 멈췄는지 / 누가 복구했는지”를 로그만으로 재구성할 수 있어야 한다.

## State Rules
- 장비 상태머신은 최소한 Idle → Ready → Processing → Alarm → Ready를 지원한다.
- Alarm 상태에서는 ResetAlarm 없이는 Processing으로 갈 수 없다.
- Maintenance 상태(점검 중)일 때는 새로운 Recipe 시작을 거부한다.

## Developer Principles
- 코드보다 문서(spec)가 우선이다. 상태 전이 규칙, 명령/응답 형식, 알람 처리 규칙은 먼저 문서화하고 그다음 구현한다.
- Host UI만 보고도 현재 장비 상태, 활성 Recipe, 진행률(%) 및 알람 여부를 이해할 수 있어야 한다.
- 이 저장소는 교육/연습/포트폴리오 목적이다. 실제 FAB 환경과 직접 연결해서는 안 된다.
