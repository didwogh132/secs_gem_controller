# 프로젝트명
SECS/GEM 기반 반도체 장비 제어 시뮬레이터

## 1. 문제 정의 (Why)
FAB 장비는 상위 Host(MES 등)과 SECS-II/GEM 프로토콜로 통신하며,
상태 보고(Idle/Ready/Processing/Alarm 등), Recipe 실행 요청(StartRecipe),
알람 보고(AlarmRaised), 알람 해제(ResetAlarm) 등을 주고받는다.

하지만 실제 장비 환경은 폐쇄적/고가라 초보 엔지니어가 학습하기 어렵다.
이 프로젝트는 실제 장비 없이도 “장비 ↔ 호스트 ↔ 오퍼레이터” 상호작용을
재현 가능한 학습용 시뮬레이션을 제공한다.

## 2. 프로젝트 목표 (What)
### 목표 1. 장비 시뮬레이터 (Equipment Simulator)
- 상태머신(Idle / Ready / Processing / Alarm / Maintenance)을 가진다.
- 진행 중인 Recipe ID, 현재 진행률(%), 알람 코드 등을 내부적으로 유지한다.
- 주기적으로 상태를 Host 쪽으로 보고(StatusUpdate).

### 목표 2. 호스트 컨트롤러 (Host Controller)
- 장비에 접속(connect).
- Recipe 시작(StartRecipe), 중단(Abort), 알람 해제(ResetAlarm) 명령 전송.
- 장비의 현재 상태/진행률/알람을 UI나 CLI로 표시.

### 목표 3. 로그 & 리포트
- Host→Equipment 명령, Equipment→Host 이벤트를 모두 타임스탬프와 함께 기록.
- 하루 단위 보고서: 어떤 Recipe가 언제 시작/완료/중단됐는지, 어떤 Alarm이 떴는지, 누가 어떻게 복구했는지.

### 목표 4. 안전/범위 제한
- 실제 가스, 진공, 플라즈마 등 위험 I/O 제어는 없다.
- 모든 것은 시뮬레이션 레벨의 상태 전이에 한정된다.
- Alarm 상태에서의 차단 규칙 등은 안전 규칙으로 강제된다.

## 3. 사용자 시나리오 (User Flow)
1. 장비 시뮬레이터 실행 → 초기 상태 Idle → Ready 전환.
2. 호스트 컨트롤러 실행 → 장비에 연결 → 현재 상태 확인.
3. 사용자가 Host에서 Recipe ID 선택 후 StartRecipe 전송.
4. 장비는 Processing 상태로 전환하고 진행률(0→100%)을 올리며 StatusUpdate 이벤트를 보냄.
5. 중간에 이상 조건 → AlarmRaised. Host는 Alarm 표시.
6. 사용자가 ResetAlarm 명령을 보내면 Alarm → Ready 복귀.
7. 모든 상호작용은 로그로 남고, 일일 리포트 생성.

## 4. 핵심 기능 요구사항
### 4.1 상태머신
- 상태: Idle, Ready, Processing, Alarm, Maintenance
- 전이 규칙:
  - Ready -> Processing : StartRecipe 명령 수신 시
  - Processing -> Alarm : 이상 조건 발생 시
  - Alarm -> Ready : ResetAlarm 승인 시
  - Processing -> Ready : 정상 완료 시
- Maintenance 상태에서는 StartRecipe 거부.

### 4.2 메시지 채널 (SECS/GEM 스타일)
- Host → Equipment:
  - Connect
  - StartRecipe {recipe_id}
  - Abort
  - ResetAlarm {alarm_code}
- Equipment → Host:
  - StatusUpdate {state, step, progress%}
  - AlarmRaised {alarm_code, description}
  - RecipeComplete {recipe_id, result}
- 실제 HSMS 바이너리 전체를 구현하지는 않는다.
  대신 Stream/Function 스타일을 흉내 낸 JSON 프레임 구조로 설계:
  `{stream, function, payload}` 등.

### 4.3 Host UI / 제어 패널
- 장비 연결 상태, 현재 상태(Ready/Processing/Alarm), 진행률(%), 활성 Recipe 표시.
- 버튼/명령:
  - Start Recipe
  - Abort
  - Reset Alarm
- 초기 버전은 CLI나 간단한 텍스트 UI로 시작 가능. (QT나 웹 UI는 이후 단계)

### 4.4 로그 / 리포트
- 모든 명령, 이벤트, 알람은 타임스탬프와 함께 기록.
- 일일 리포트: Recipe 타임라인, Alarm 히스토리, 최종 장비 상태.
- 목표: 로그만 보고 “왜 장비가 멈췄는지 / 누가 복구했는지” 설명 가능해야 함.

### 4.5 학습/디버깅 편의성
- 현재 상태와 다음 가능한 전이(예: Ready 상태에서 가능한건 StartRecipe뿐)를 보여주는 상태머신 가시화.
- 최근 N개의 메시지(Host→Eqp, Eqp→Host)를 리스트로 확인할 수 있는 뷰.

## 5. 범위 밖 (Out of Scope)
- 실제 장비 IO 제어(밸브, 압력, 온도 제어 등)
- 상용 MES 연동
- 실제 공정 레시피 파라미터(온도/압력 곡선)의 정확한 시뮬레이션

## 6. 미해결 질문 / 엣지 케이스
- Alarm 상태에서 사용자가 ResetAlarm 없이 StartRecipe를 시도하면 무엇을 반환할 것인가? (거부? 추가 Alarm?)
- Maintenance 상태에서 StartRecipe를 강제로 호출하면?
- Host가 명령을 보냈는데 Equipment 응답이 없으면 타임아웃을 어떻게 처리할 것인가?
- 동시에 두 Recipe 요청이 들어오면 어떻게 큐잉 또는 거부할 것인가?
- 로그에 “사용자 ID”까지 기록할 것인가, 아니면 시스템 단위만 기록할 것인가?

## 7. 성공 기준
- Host UI만 보고 현재 장비 상태, 활성 Recipe, 알람 여부, 진행률을 이해할 수 있어야 한다.
- 로그만 보고도 “어떤 시점에 어떤 명령이 갔고, 어떤 Alarm이 떴고, 어떻게 복구했는지”를 재구성할 수 있어야 한다.
- 새로운 Recipe나 상태 전이 규칙을 추가할 때 전체 프로그램을 갈아엎지 않고 일부 로직/설정만으로 확장이 가능해야 한다.
