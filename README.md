<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=WaferTrack&fontColor=ffffff&fontSize=60&fontAlignY=36&desc=MES%20%C3%97%20Autonomous%20Pallet%20AGV%20for%20a%20Wafer%20Inspection%20Line&descAlignY=58&descSize=16&animation=fadeIn" width="100%">

### 🛰️ 원판 한 장의 일생을 끝까지 따라가는 MES, 가득 찬 팔레트를 알아서 빼 가는 AGV

<sub>모블교육센터 융합 3기 2팀 최종 프로젝트 · <b>실시간 영상을 분석한 제품 자동 정렬 및 분류 시스템</b> · 2026.11.12 ~ 12.17</sub>

<br>

![C#](https://img.shields.io/badge/C%23-.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Dapper-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-MQTTnet_·_Mosquitto-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-110_tests-5C2D91?style=for-the-badge)

![Team](https://img.shields.io/badge/팀_프로젝트-7인-334155?style=for-the-badge)
![Role](https://img.shields.io/badge/R6_담당-MES_서버_·_DB_·_관리_웹_·_AGV-0EA5E9?style=for-the-badge)

<br>

<img src="docs/images/line_agv_parallel.gif" width="95%">
<br><sub>검사 라인이 불량 원판을 마킹하는 동안, AGV가 만재 팔레트를 반출하고 빈 팔레트를 채워 넣는다 (2.5배속)</sub>

</div>

<br>

## 📌 한눈에 보기

| | |
|---|---|
| **라인** | 인쇄 패턴을 붙인 **웨이퍼 모형**을 한 장씩 공급 → CAM1 다이별 검사 → 로봇 분기 → OK는 팔레트 적재 · NG는 플로터가 불량 다이에 마킹 후 수거 |
| **내 역할 (R6)** | 라인의 모든 보고를 받아 **기록 · 판단 · 표시**하는 **MES 서버 · DB · 관리 웹**, 만재 팔레트를 교체하는 **AGV 배차 프로그램 + AGV 차량 주행 본체** |
| **MES** | C# ASP.NET Core(.NET 10) · Dapper + SQLite(표 12개) · MQTTnet · REST + SSE 웹 5화면 · 엑셀 6시트 |
| **AGV** | Raspberry Pi 4륜 탱크식 · 라인 센서 5개로 H자 테이프 주행 · 서보 포크로 팔레트 들기/내리기 |
| **규모** | MES · 배차 C# 약 **5,500줄**, AGV Python 약 **3,400줄**, xUnit 시험 메서드 **110개** |
| **포인트** | 이벤트 **멱등 저장** · 단일 게이트 직렬 처리 · **SPC 연속 불량 경고** · **OEE(E10)** · 배차 **ACK 재전송 · 재시작 시 일시정지 복구** · AGV **11111 표식 세기** 주행 |

<br>

<div align="center">
<img src="docs/images/line_overview.jpg" width="32%"> <img src="docs/images/agv_on_track.jpg" width="42%"> <img src="docs/images/pallet_docks.jpg" width="23.5%">
<br><sub>검사 · 마킹 라인 &nbsp;|&nbsp; H자 테이프 경로 위 AGV &nbsp;|&nbsp; 라인 쪽 A · B 팔레트 도크</sub>
</div>

<br>

## 🧩 시스템 구성

```mermaid
flowchart TB
    subgraph EQ["① 설비"]
      direction LR
      FEED["공급 · 벨트 · 게이트<br>Arduino"] ~~~ CAM["CAM1 · CAM2 · CAM3"] ~~~ ROBOT["myCobot"] ~~~ PLOT["XY 플로터"]
    end
    R1["② 라인 컨트롤러 (R1 · C#)<br>전체 동작 허가는 여기 한 곳"]
    subgraph MINE["⭐ R6 조민경"]
      direction LR
      MES["③ MES 서버<br>ASP.NET Core<br>추적 · 로트 · 알람 · SPC · KPI"]
      DISP["AGV 배차 프로그램<br>대기열 · 재전송 · 도크 허가"]
      DB[("SQLite<br>표 12개")]
      AGV["🚜 AGV (Raspberry Pi)<br>H자 라인 주행 · 포크"]
      MES --- DB --- DISP
      DISP -- "agv/cmd SWAP" --> AGV
      AGV -- "agv/event · agv/state" --> DISP
    end
    WEB["④ MES 관리 웹 (REST · SSE)<br>대시보드 · 원판 추적 · 팔레트 · 알람 · 로트"]
    WPF["④ WPF 운전 화면 (R7)"]
    EQ <--> R1
    R1 -- "line/+/event · line/state · line/alarm" --> MES
    MES -- "EVENT_SAVED · mes/line/cmd" --> R1
    R1 -- "SWAP_REQUEST" --> DISP
    DISP -- "DOCK_ACCESS_REQUEST · SWAP_ACK/DONE" --> R1
    MES --> WEB
    MES --> WPF
    style MINE fill:#e0f2fe,stroke:#0ea5e9
```

> **배차를 MES 밖으로 뺀 이유** — MES 웹 서버를 재시작해도 AGV 작업이 끊기면 안 되기 때문입니다.
> MES는 **기록 · 로트 · 화면**, 배차 프로그램은 **AGV 판단**을 맡고 둘은 같은 DB 파일을 씁니다. (R1 · R7과 역할 분담 v2 협의, 2026-11-18)

<br>

## 👥 팀 구성

| 역할 | 이름 | 담당 |
|:---:|---|---|
| R1 | 우지훈 (부팀장) | C# 라인 컨트롤러 · 공통 통신 규격 · 통합 |
| R2 | 김승환 | 공급 · 벨트 · 게이트 · IR, 기구 · 배선 · 아두이노 |
| R3 | 양승희 | CAM1 검사 · 원판 번호 · YOLO 비교 실험 |
| R4 | 김상원 | myCobot · 티칭 · CAM3 · 팔레트 확인 |
| R5 | 조영준 | CAM2 · XY 플로터 · 좌표 보정 · 마킹 확인 |
| **R6** | **조민경** | **MES 서버 · DB · 관리 웹 · MQTT 브로커 운영 · AGV 배차 · AGV 차량** |
| R7 | 이성민 (팀장) | WPF 운전 화면 · 팀 GitHub 관리 · 검토 · 병합 |

> 팀 원본 저장소: [smlee11-hash/Moble-Final-Team-Project](https://github.com/smlee11-hash/Moble-Final-Team-Project) — 이 저장소에는 **제가 담당한 `mes/` · `agv/` 코드와 R6 협의 회신 문서**만 담았습니다.

<br>

## 🖥 MES 관리 웹

<table>
<tr>
<td width="50%"><img src="docs/images/mes_dashboard.jpg"><br><sub><b>대시보드</b> — 투입 · OK · NG · 수율 · UPH · OEE, 처리 추이, 불량 파레토, 다이 위치별 불량률, 설비 상태(E10)</sub></td>
<td width="50%"><img src="docs/images/mes_trace_detail.jpg"><br><sub><b>원판 추적</b> — "24번 원판: 검사 NG(D3 끊김) → 마킹 1점 → NG 수거함에 있음" 한 문장 답 + 웨이퍼 맵</sub></td>
</tr>
<tr>
<td><img src="docs/images/mes_pallets_agv.jpg"><br><sub><b>팔레트 · AGV</b> — 도크별 팔레트 전자 맵(칸마다 원판 번호), AGV 상태와 배차 기록</sub></td>
<td><img src="docs/images/mes_alarms.jpg"><br><sub><b>알람 · 보류</b> — 발생 → 확인(누가) → 해제, 지속 시간 · MTTR · MTBF</sub></td>
</tr>
</table>

<div align="center">
<img src="docs/images/mes_recipe_lot.gif" width="49%"> <img src="docs/images/mes_trace.gif" width="49%">
<br><sub>레시피 새 버전 등록 · 다음 로트 예약 &nbsp;|&nbsp; 로트별 처리 건 목록 → 원판 한 장의 이력 추적</sub>
</div>

<br>

| 기능 | 실제 공장 개념 | 내용 |
|---|---|---|
| 원판 추적 | Traceability | 로트별 처리 건(판정 · 불량 다이 · 마킹 · 위치 · 보류) → 한 문장 답 + 웨이퍼 맵 + 시간순 기록 + 재투입 이력 |
| SPC 연속 불량 | SPC · Auto Hold | **같은 다이 위치 3장 연속 불량** → 경고. 설정으로 공급 자동 보류 + 사유 남기고 해제 |
| 알람 관리 | Alarm Management | 발생 → 확인 → 해제, MTTR · MTBF |
| 로트 전환 | Lot Tracking | 웹에서 다음 로트 예약 → 라인이 비면 R1 `ACTIVATE_LOT`으로 이전 로트 종료 + 새 로트 적용을 한 번에 |
| 레시피 버전 | Recipe Mgmt | 고치지 않고 **새 버전**으로 저장, 로트 시작 때 사본 고정 |
| 실물 재검 | Hold · Rework | 원판 보류 → 이송 중이면 분리 예약, 이미 끝났으면 위치와 함께 회수 대상 |
| 팔레트 맵 | FOUP map | 도크 · 팔레트 · 칸별 원판 번호 |
| KPI · OEE | Yield · OEE · E10 | 수율 · UPH · 택트 · 불량 파레토 · 마킹 정확도, 가용률 × 성능 × 품질 |
| 엑셀 | Report | 요약 · 원판 · 다이 · 마킹 · 알람 · 이벤트 6시트 (ClosedXML) |

<br>

## 🔧 MES 핵심 설계

<details open>
<summary><b>1. 같은 이벤트는 한 번만 — 멱등 저장 + 저장 확인(EVENT_SAVED)</b></summary>
<br>

라인 컨트롤러는 MES의 저장 확인을 못 받으면 **같은 이벤트 ID로 다시 보냅니다.**
`events.msg_key`에 UNIQUE 제약을 두고, 같은 ID가 다시 오면 **내용까지 비교**해 재전송과 충돌을 구분합니다.

```csharp
if (EventIdOf(p) is { } eid)
{
    key = "e:" + Sha1(eid);
    var prev = t.Q<string?>("SELECT payload FROM events WHERE msg_key=@key", new { key });
    if (prev.Count > 0)
    {
        var same = Canonical(Strip(old)) == Canonical(Strip(p));
        _rec = same ? Rec.Duplicate     // 재전송 → 저장 안 하고 EVENT_SAVED만 다시 답함
                    : Rec.Conflict;     // 같은 ID·다른 내용 → 처음 내용 유지 + EVENT_CONFLICT 알람
        return false;
    }
}
```

| 상황 | MES 동작 |
|---|---|
| 처음 온 이벤트 | 저장 → `EVENT_SAVED` |
| 같은 ID · 같은 내용 (재전송) | 저장 안 함 → `EVENT_SAVED` 다시 |
| 같은 ID · 다른 내용 | 처음 내용 유지 → `EVENT_CONFLICT` + 경고 알람 |

`FakeLine --lose-acks`로 저장 확인 10%를 일부러 잃어도 DB에는 한 번만 남는 것을 시험했습니다.
</details>

<details>
<summary><b>2. 동시 요청은 한 줄로 — <code>SemaphoreSlim</code> 게이트</b></summary>
<br>

MQTT 메시지와 웹 명령(알람 확인 · 보류 해제 · 로트 예약)이 동시에 들어와도
`MesService`의 게이트 하나로 **한 번에 하나씩** 처리해 DB 경합 · 이중 처리를 막습니다.
처리 도중 예외가 나면 **그 처리에서 만든 응답만 버려** 되돌린 내용이 밖으로 나가지 않게 했습니다.

```csharp
private async Task<T> Locked<T>(Func<T> f)
{
    await _gate.WaitAsync();
    var mark = _after.Count;                                   // 이전 처리의 대기 응답은 유지
    try { return f(); }
    catch { _after.RemoveRange(mark, _after.Count - mark); throw; }  // 실패한 처리의 응답만 폐기
    finally { _gate.Release(); }
}
```
</details>

<details>
<summary><b>3. SPC — 같은 다이 위치 N장 연속 불량</b></summary>
<br>

원판마다 다이 4개(D1~D4)의 불량 여부를 위치별 카운터에 쌓고, 정상이 나오면 그 위치만 초기화합니다.
N은 기본 3이며 **레시피의 `spc_n`이 있으면 그 값을 우선**합니다.

```csharp
foreach (var die in _spc.Keys.ToList())
{
    if (ng.Contains(die)) _spc[die].Add(disc.Id); else _spc[die].Clear();
    if (_spc[die].Count >= n) TriggerHold(t, lot, die, _spc[die].TakeLast(n).ToList(), n, now);
}
```

기본은 **경고만 내고 공급은 계속**(R1과 협의, 2026-11-17)이고, `SpcAutoHold=true`일 때만 `HOLD_FEED` 명령으로 공급을 멈춥니다.
</details>

<details>
<summary><b>4. OEE — 라인 상태를 SEMI E10으로 기록</b></summary>
<br>

라인 컨트롤러의 `line/state` 전환을 `equipment_states`에 구간으로 쌓고 E10 분류(PRODUCTIVE · STANDBY · …)로 묶어 계산합니다.

| 지표 | 계산 |
|---|---|
| 가용률 | 가동 시간 ÷ 계획 시간 (E10 PRODUCTIVE − 알람 구간) |
| 성능 | 이상 사이클 × 검사 수 ÷ 가동 시간 — 이상 사이클은 로트에 고정된 레시피 값 |
| 품질 | OK ÷ 검사 수 |
</details>

<details>
<summary><b>5. DB — 표 12개</b></summary>
<br>

```mermaid
erDiagram
    recipes ||--o{ lots : "버전 사본 고정"
    lots ||--o{ discs : ""
    discs ||--o{ die_results : "다이 4개"
    discs ||--o{ marks : "마킹 점"
    discs ||--o{ events : ""
    lots ||--o{ alarms : ""
    lots ||--o{ holds : "SPC · 재검"
    pallets ||--o{ pallet_slots : "칸"
    discs ||--o| pallet_slots : "적재"
    agv_tasks ||--o{ agv_dock_requests : "도크 허가"
    events {
        string msg_key UK "멱등 키"
        string topic
        string payload
    }
    discs {
        int disc_no
        int pass_no
        string result
        string cycle_id
    }
    agv_tasks {
        string cmd_id
        string status
        int retries
        string step
    }
```

설치 없이 파일 하나로 동작하도록 SQLite를 쓰고, 처음 실행 때 표를 자동 생성합니다. ([표 정의](mes/sql/schema_sqlite.sql) · [DB 설계](mes/docs/DB_설계.md))
</details>

<br>

## 🚜 AGV — 만재 팔레트 자동 교체

<div align="center">
<img src="docs/images/agv_swap.gif" width="60%">
<br><sub>A 팔레트가 가득 차면 → 들어서 OUT1로 반출 → 예비 빈 팔레트를 가져와 A 도크에 놓고 대기 위치로 (2.2배속)</sub>
</div>

<br>

<div align="center">
<img src="docs/images/agv_angle.jpg" width="32%"> <img src="docs/images/agv_top.jpg" width="32%"> <img src="docs/images/agv_bottom_sensors.jpg" width="32%">
<br><sub>4륜 탱크식 차체 · MG90S 서보 포크 &nbsp;|&nbsp; L298N 2개 + Adeept Robot HAT(PCA9685) &nbsp;|&nbsp; 바닥 라인 센서 5개 (L · s1~s3 · R)</sub>
</div>

### 하드웨어

| 항목 | 내용 |
|---|---|
| 구동 | TT 모터 4개 탱크식 — 좌우 바퀴를 반대로 돌려 **제자리 회전** (조향 서보 없음) |
| 제어 | Raspberry Pi + Adeept Robot HAT (PCA9685, I²C, 50 Hz) · L298N 2개 (앞바퀴 / 뒷바퀴) |
| 포크 | 서보 1개 (PCA9685 1번 채널) |
| 센서 | 적외선 라인 센서 5개 — 3채널 기판(s1~s3) + 양쪽 단일 센서(L · R) |
| 출력 상한 | 최종 출력 **50% 이하**, 자동 회전 55% 이하 |

### H자 경로와 교체 순서

<img src="agv/docs/작업_테이프_배치.png" align="right" width="38%">

- 세로선 2개(간격 20 cm) — 위 끝 **A · B 도크**(라인 쪽), 아래 끝 **OUT1 · OUT2**(반출)
- 가로선 십자 **XA · XB** = 대기 위치, 바깥 곁가지 **S1 · S2** = 예비 빈 팔레트
- 모든 끝에 굵은 정지선, 포크가 앞이라 모든 도크에 **앞으로** 진입

**A 교체 1회**
`XA` → **A 들기** → `OUT1` 내리기 → **S1 들기** → **A 내리기** → `XB` 대기
(B 교체는 대칭: `XB → B → OUT2 → S2 → B → XA`)

<br clear="right">

### 🔧 AGV 핵심 구현

<details open>
<summary><b>1. 자이로 없이 "11111"을 세어 위치 파악</b></summary>
<br>

센서 5개가 모두 검정인 **`11111` = 표식**(교차점 · 정지선)만 셉니다. 구간 계획에 교차점 번호(J1~J8)와 동작(통과 / 정지 / 회전 준비)을 미리 적어 두고,
몇 번째 표식인지로 지금 위치를 판단합니다.

| 센서 패턴 | 판단 |
|---|---|
| `01110` · `00100` | 선 가운데 → 직진 |
| `01100` · `00110` | 처음 3틱 직진, 치우침이 이어지면 약하게 보정 |
| `01000` · `00010` | 즉시 보정 |
| `11111` (3틱 연속) | **표식 1건** — 통과 교차점이면 일정 거리 동안 조향 반응을 막아 가로선에 끌려가지 않게 |
| `00000` | 선 놓침 → 마지막으로 본 쪽으로 꺾으며 전진, 거리 · 시간 상한을 넘으면 정지 후 좌우 찾기 |

제자리 90° · 180° 회전도 각도 대신 **"새 선이 s2에 잡히는 순간"** 으로 끝을 판정하고, 회전 끝이 `01110`이 아니면 선 쪽으로 더 돌아 맞춥니다.
</details>

<details>
<summary><b>2. 배차 프로그램 — 놓치지 않고, 두 번 보내지 않고</b></summary>
<br>

```mermaid
sequenceDiagram
    participant R1 as 라인 컨트롤러(R1)
    participant D as 배차 프로그램(R6)
    participant A as AGV(R6)
    R1->>D: SWAP_REQUEST (A 만재)
    D->>D: 예비 팔레트 확인 · 바쁘면 대기열
    D->>R1: DOCK_ACCESS_REQUEST
    R1-->>D: DOCK_ACCESS_RESULT (허가)
    D->>A: agv/cmd SWAP
    Note over D,A: 3초 안에 ACK 없으면<br/>같은 명령 번호로 1회 재전송
    A-->>D: ACK → 단계별 agv/event
    D->>R1: SWAP_PROGRESS … SWAP_DONE
```

| 상황 | 처리 |
|---|---|
| AGV가 명령을 못 받음 | 3초 안에 ACK 없으면 **같은 번호로 1회 재전송** → 그래도 없으면 알람 + R1에 지연/실패 보고 |
| AGV가 바쁨 · 두 번째 교체 요청 | **대기열**에 넣고 순서대로 |
| 도크 허가 거절 · 무응답 | 5초 뒤 같은 작업 · 새 요청 ID로 다시 요청 |
| 빈 팔레트를 놓고 20초 안에 이탈 보고 없음 | R1에 `DELAYED`, 현장 확인 알람 |
| **배차 프로그램 재시작 · 브로커 재연결** | 끝나지 않은 작업이 있으면 **일시정지 상태로 시작** → 작업자가 차량 · 팔레트를 확인하고 [재개]해야 다시 보냄 |
| 송신 여부 불명확 | 같은 명령 번호로 `SWAP_RECEIPT_QUERY` → 차량이 **미수신 + 재실행 차단**을 함께 확인한 경우에만 해제 |

> "자동으로 다시 출발"보다 **"사람이 확인하기 전에는 움직이지 않음"** 을 기본값으로 둔 것이 가장 고민한 부분입니다.
</details>

<details>
<summary><b>3. 차량 안전</b></summary>
<br>

- 모든 구동은 `Hardware.drive()` **한 곳**을 지나며 출력 상한 50%를 적용
- 좌 · 우 바퀴 방향 확인 전에는 작업 주행을 막고 바퀴 하나씩 시험만 허용
- 시작 때 모터 채널 중복 · HAT 모터 단자 겹침 · 포크 채널 충돌을 검사 → 문제 있으면 구동하지 않음
- 화면 신호가 끊기면 정지(작업 1.5초 · 손 조종 0.35초), 작업 하나 600초 초과 시 정지
- 회전 실패 · 선 놓침 · 표식 누락/초과 → 4모터 정지 + 포크 · 다음 단계 차단, 현장 확인 후 **[실패 확인]** 전에는 새 작업 거부
- 정지는 한 채널 쓰기가 실패해도 **8채널 모두** 끄기를 시도
</details>

<br>

## 🤝 R1(라인 컨트롤러)과의 협의

통신 규격을 혼자 정하지 않고 **문서로 묻고 답하며** 맞췄습니다. 제가 작성한 회신 문서를 [`docs/협의/`](docs/협의)에 모았습니다.

| 날짜 | 주제 |
|---|---|
| 11-17 | MES 명령 토픽 · SPC는 경고만 (공급 계속) |
| 11-19 | 로트 활성화 · AGV 도크 허가 · 최종 이탈 후 재개 |
| 11-21 · 11-24 | 통합 점검 · 수동 점검 (만재 전 수동 교환 `SWAP_TEST`) |
| 11-25 | MQTT 브로커 persistence |
| 12-01 · 12-03 | 재시작 없는 운전 복구 · 재시작 시 원판 제거 이력 · NG 수거함 비움 |
| 12-07 · 12-11 | 버튼 소프트웨어 정지 · AGV 교체 중단 복구 확인 |

토픽 전체: [통신계약_MES_v0.1](mes/docs/통신계약_MES_v0.1.md) · REST: [REST_API](mes/docs/REST_API.md)

<br>

## 🧪 가짜 라인으로 먼저 완성하기

부품이 오기 전에 MES · WPF를 먼저 만들 수 있도록, 라인 컨트롤러가 보낼 메시지를 **신호표 순서 그대로** 흉내 내는 `WaferMes.FakeLine`을 만들었습니다.
불량은 인쇄한 **웨이퍼 스티커 정답표**와 똑같이 나옵니다.

| 옵션 | 시연 내용 |
|---|---|
| `--spc-demo` | 4 · 5 · 6번째 원판이 모두 D2 불량 → SPC 경고 |
| `--faults` | 공급 걸림 · 검사 실패 · 번호 불일치 · 마킹 다이 밖 · 로봇 정비 |
| `--agv-drop-ack` | AGV가 첫 명령을 못 받은 척 → 재전송 |
| `--lose-acks` | 저장 확인 10% 유실 → 같은 ID 재전송, DB엔 한 번만 |
| `--manual-ack` | 알람을 웹에서 [확인]해야 해제 |

xUnit 시험은 브로커 없이 돌도록 구성했습니다 — `MesServiceTests`(71) · `AgvDispatcherTests`(37) · `MesRecoveryTests`(2).

<br>

## 📁 폴더 구조

```
WaferTrack-MES-AGV/
├── mes/
│   ├── WaferMes.sln
│   ├── src/WaferMes/
│   │   ├── Program.cs · Api.cs · Contracts.cs       # 시작 · REST + SSE · 토픽/상태 약속
│   │   ├── Data/Db.cs · Rows.cs                     # SQLite, 표 12개 자동 생성
│   │   ├── Services/MesService.cs                   # ★ 추적 · 로트 · 알람 · SPC · 재검
│   │   ├── Services/KpiCalc.cs                      # 수율 · UPH · 파레토 · OEE(E10)
│   │   ├── Services/MqttWorker.cs                   # 연결 · 재연결 · 순서 처리
│   │   ├── Services/ExcelExport.cs · Story.cs       # 엑셀 6시트 · "7번 원판 어떻게 됐어?"
│   │   └── wwwroot/                                 # 관리 웹 5화면 (오프라인 Chart.js)
│   ├── tools/WaferMes.FakeLine/                     # 가짜 라인 + 가짜 AGV
│   ├── tests/WaferMes.Tests/                        # xUnit
│   ├── sql/ · docs/ · deploy/                       # 표 정의 · 설계 문서 · Mosquitto 설정/로그 도구
├── agv/
│   ├── dispatcher/                                  # AGV 배차 프로그램 (C#, MES와 같은 DB)
│   ├── v4/agv_v4.py · agv_v4.html                   # 차량 주행 본체 · 조종 화면 (Pi)
│   ├── v4/agv_v4_mqtt.py                            # MQTT 명령 수신 + 수신 기록(SQLite)
│   └── docs/                                        # 테이프 배치도 · 진행 기록
└── docs/협의/                                        # R6가 작성한 R1 협의 회신
```

<br>

## ▶️ 실행 방법

**MES (PC, .NET 10 SDK)**
1. Mosquitto 설치 후 서비스 시작 (다른 PC 접속 시 [`mes/deploy/mosquitto.conf`](mes/deploy/mosquitto.conf) 반영)
2. `mes/run_mes.bat` → `agv/dispatcher/run_dispatcher.bat` → `mes/run_fake_line.bat`
3. 브라우저 `http://127.0.0.1:5000`

**AGV (Raspberry Pi)**
```sh
python3 agv/v4/agv_v4.py --sim --port 8004          # 하드웨어 없이 화면만
python3 agv_v4_mqtt.py --port 8004 --mqtt-host <브로커 주소>   # 실차 + MQTT
ssh -L 8004:127.0.0.1:8004 pi@<Pi 주소>               # 노트북에서 화면 보기
```

자세한 설정: [MES README](mes/README.md) · [AGV v4 README](agv/v4/README.md)

<br>

## 💭 돌아보며

- **"기록이 틀리지 않는 것"이 MES의 전부**라는 걸 배웠습니다. 재전송 · 늦게 온 보고 · 재시작 같은 경계 상황을 하나씩 R1과 문서로 맞추며, 같은 메시지가 두 번 와도, 순서가 바뀌어도 DB가 현장과 같도록 만드는 데 대부분의 시간을 썼습니다.
- AGV는 자이로나 엔코더 없이 **센서 5개 패턴만으로** 위치를 알아야 했습니다. 표식을 "세는" 방식으로 바꾸고, 실패하면 무조건 멈춘 뒤 사람이 확인하게 만들어 **A · B 교체를 실물로 완주**할 수 있었습니다.
- MES · 배차 프로그램부터 AGV 주행까지 한 사람이 끝까지 맡아, 명령이 **화면에서 바퀴까지** 어떻게 이어지는지 직접 연결해 볼 수 있었습니다.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=100&section=footer" width="100%">
