# KeyStitch v2 기획 문서: Lan Mouse + macOS Virtual HID 전환안

> 상태: Draft (Phase 0 착수 전 검토)
> 작성일: 2026-12-22
> 대상 환경: Windows 호스트(물리 키보드·마우스) → macOS 26 (Tahoe, Apple Silicon) 클라이언트

관련 기존 문서:
- [key-remaps.md](./key-remaps.md) — 현행 서버 측 키 리맵 규칙 및 한계
- [audio-relay.md](./audio-relay.md) — AOO/Opus 오디오 릴레이 설계 (별도 데몬)
- [input-leap-macos-client-handoff.md](./input-leap-macos-client-handoff.md) — 현행 macOS 클라이언트 핸드오프 및 가상 HID 필요성 기록
- [clipboard-and-safari-review.md](./clipboard-and-safari-review.md) — 대용량 클립보드 지연 및 Safari 입력 세션 미해결 이슈
- [ime-han2-reselect-experiment.md](./ime-han2-reselect-experiment.md) — `F19` → `Gureum.han2` 강제 재선택 실험 기록

---

## 1. 문서 개요 및 전환 배경

### 1.1 현행 KeyStitch v1 (Input Leap 포크)의 한계

1. **상위 프로젝트 유지보수 종료**
   - 기반 프로젝트인 **Input Leap은 2026년 7월 공식 아카이브(read-only)** 되었다. 앞으로의 macOS·Windows 보안 정책 변화나 버그 수정은 자체 포크가 전담해야 하는 상태다.
2. **구조적 입력 변환 병목 (KeySym 5단계 변환)**
   - 현행 경로는 `Windows 스캔코드 → X11 KeyID(KeySym) → macOS KeyMap 역조회 → TISSetInputMethodKeyboardLayoutOverride(setGroup) → CGEventPost`를 거친다. 레이아웃이나 모디파이어 상태가 조금만 어긋나도 키 매핑·한글 조합이 쉽게 깨진다.
3. **유저스페이스 합성 이벤트(`CGEventPost`)와 `TISSelectInputSource`의 근본 한계**
   - macOS 클라이언트([OSXKeyState.cpp](../src/lib/platform/OSXKeyState.cpp))는 `CGEventCreateKeyboardEvent` + `CGEventPost(kCGHIDEventTap, ...)`로 이벤트를 주입한다. WindowServer, WebKit(Safari), IMK(애플 두벌식·구름)는 실제 USB HID 장치와 유저스페이스 합성 `CGEvent`를 다르게 취급한다.
   - `TISSelectInputSource` 호출 성공은 메뉴바 표시 변경만 의미하며, 포그라운드 입력 필드(특히 Safari 주소창/웹 입력창)의 IMK 세션 전환이나 조합 종료를 보장하지 못한다.
   - 이로 인해 Safari 자소 분리, 메뉴바-실제 입력 불일치, `F19` + 75ms sleep + `han2` 강제 재선택 등 우회 코드가 계속 누적되었다.

### 1.2 핵심 목표 (Goals)

- Windows 서버(물리 키보드/마우스) → macOS 26 (Tahoe, Apple Silicon) 클라이언트 환경에서 **Safari, Chrome, 네이티브 앱(TextEdit, Terminal 등), Secure Input 비밀번호 입력창, 애플 두벌식 및 구름 입력기** 전반에 걸쳐 **물리 USB 키보드와 동등한 한글 조합 및 한영전환 안정성**을 확보한다.
- 기존 KeyStitch 필수 기능을 모두 계승한다.
  - 화면 경계 자동 이동 및 즉시 반송 방지(bounce guard)
  - 마우스 사이드 버튼(`XBUTTON1`/`XBUTTON2`) 전달
  - 송신 측 Direct / Tap-Hold / Chord 키 리맵
  - 키보드·마우스 입력을 방해하지 않는 클립보드 공유
- 오디오 릴레이(`input-leap-audios` / `input-leap-audiod`, AOO+Opus, UDP `24801`)는 입력 계층과 **완전히 분리된 독립 컴포넌트**로 유지한다.

### 1.3 비목표 (Non-Goals)

- 자체 Apple DriverKit 드라이버 개발 및 Apple 공증(Notarization) — 이미 서명·공증된 오픈소스 `Karabiner-DriverKit-VirtualHIDDevice`를 활용한다.
- 구름 입력기(`org.youknowone.Gureum`) 내부 소스 패치 유지.
- 1차 전환 단계에서 macOS → Windows 역방향(Mac 서버) 제어 최적화.
- 오디오 릴레이를 `lan-mouse` 바이너리나 프로토콜에 통합하는 작업.

---

## 2. 목표 아키텍처 (Target Architecture)

### 2.1 End-to-End 데이터 흐름

```mermaid
flowchart TD
    subgraph WIN["Windows Host (물리 입력 송신)"]
        W_HW["물리 키보드 · 마우스"]
        W_CAP["lan-mouse input-capture (WH_KEYBOARD_LL / WH_MOUSE_LL)"]
        W_NORM["한국어 키 · 확장 스캔코드 정규화 (VK_HANGUL / 0xE038)"]
        W_REMAP["keystitch-remap (Direct / Tap-Hold / Chord)"]
        W_PROTO["lan-mouse-proto (DTLS/UDP 4242, 스캔코드)"]
        W_CLIP["Clipboard Sync (TCP/TLS 별도 채널)"]
        W_HW --> W_CAP --> W_NORM --> W_REMAP --> W_PROTO
        W_CAP -.-> W_CLIP
    end

    subgraph MAC["macOS 26 Client (일반 사용자 + 최소 권한 root Helper)"]
        M_USER["lan-mouse 데몬 (User 권한: 네트워크 · 경계 · 클립보드 · CLI/트레이)"]
        M_MOUSE["마우스 에뮬레이션 (CGEvent 또는 VirtualHID Pointing)"]
        M_IPC["Unix Domain Socket (LOCAL_PEERCRED UID 검증)"]
        M_HELPER["keystitch-vhid-helper (root LaunchDaemon)"]
        M_SOCK["/Library/Application Support/org.pqrs/tmp/rootonly/"]
        M_KBD_DAEMON["Karabiner-VirtualHIDDevice-Daemon (Protocol v7)"]
        M_DEXT["org.pqrs.Karabiner-DriverKit-VirtualHIDDevice (DriverKit dext)"]
        M_OS["IOKit → WindowServer → IMK / Safari · Chrome · 전체 앱"]

        M_USER --> M_MOUSE --> M_OS
        M_USER --> M_IPC --> M_HELPER --> M_SOCK --> M_KBD_DAEMON --> M_DEXT --> M_OS
    end

    W_PROTO -->|"DTLS/UDP 4242"| M_USER
    W_CLIP -.->|"TCP/TLS"| M_USER

    subgraph AUDIO["독립 오디오 릴레이 (변경 없음)"]
        A_MAC["input-leap-audios (CoreAudio / BlackHole 2ch)"]
        A_WIN["input-leap-audiod (WASAPI)"]
        A_MAC -->|"AOO + Opus (UDP 24801)"| A_WIN
    end
```

### 2.2 핵심 설계 결정 (ADR)

#### ADR-1: 기반 프로젝트로 `feschber/lan-mouse` 선택

- **스캔코드 기반 프로토콜**: `input-event/src/scancode.rs`에 하드웨어 스캔코드가 정규화되어 있어 Input Leap의 KeySym 기반 5단계 변환이 원천적으로 사라진다.
- **Cargo workspace 모듈 분리**: `input-capture`, `input-emulation`, `input-event`, `lan-mouse-proto`, `lan-mouse-ipc`, 프론트엔드(`lan-mouse-cli`, `lan-mouse-gtk`)가 깔끔하게 분리되어 있어 macOS 백엔드와 송신 측 리맵 계층만 국소적으로 추가/교체할 수 있다.
- **전송 계층 분리**: 입력은 DTLS/UDP(`4242`), 클립보드는 별도 TCP/TLS 채널로 분리되어 대용량 클립보드 전송이 마우스/키보드 지연을 유발하는 문제를 구조적으로 차단한다.
- **라이선스 호환성**: `lan-mouse`는 GPLv3이며, `Karabiner-DriverKit-VirtualHIDDevice`는 오픈소스(데몬 IPC 경유)이고 Rust `karabiner-driverkit` 크레이트는 MIT/Apache-2.0 계열이라 법적/배포상 충돌이 없다.

#### ADR-2: macOS 권한 분리 (User Daemon + Root Virtual HID Helper)

- **제약**: `Karabiner-VirtualHIDDevice-Daemon`의 IPC 소켓은 `/Library/Application Support/org.pqrs/tmp/rootonly/` 아래에 위치하며 **root 권한 프로세스만 접속 가능**하다.
- **결정**:
  - **Phase 0~1 PoC**: 빠른 검증을 위해 `sudo` 단일 프로세스로 구동해 IME·키보드 동작부터 확정한다.
  - **Phase 3 운영 전환**: `lan-mouse` 본체(네트워크 노출·클립보드·UI)는 일반 사용자 권한으로 유지하고, **키보드 HID 리포트 전송만 담당하는 초소형 root `LaunchDaemon` (`keystitch-vhid-helper`)** 을 분리한다.
  - IPC는 권한 제한된 Unix Domain Socket(`0600` 또는 전용 그룹)으로 열고, `LOCAL_PEERCRED`로 허용된 사용자 UID만 수락하며, 프로토콜은 고정 길이 바이너리 메시지(키보드 리포트 / All-Keys-Up / 상태 조회 / Ping)만 허용해 공격 표면을 최소화한다.

#### ADR-3: 하이브리드 입력 주입 전략 (키보드 Virtual HID + 마우스 `CGEvent` 우선)

- **결정**:
  - 키보드 입력은 **100% `Karabiner-DriverKit-VirtualHIDDevice` (`virtual_hid_keyboard_report`)** 로 주입한다.
  - 마우스 이동·스크롤·클릭은 1차적으로 `lan-mouse`의 기존 macOS `CGEvent` 경로를 재사용한다.
- **필수 게이트(Phase 0)**: Virtual HID 키보드로 누른 모디파이어(`Command`, `Shift`, `Option`, `Control`)가 `CGEvent` 마우스 클릭/드래그(`Cmd+클릭`, `Shift+드래그`, `Cmd+스크롤`)와 macOS WindowServer에서 정상 결합되는지 반드시 실측한다.
- **분기 조건**: 모디파이어 결합이 불일치하거나 누락되면 Phase 4를 앞당겨 마우스도 `virtual_hid_pointing_report`로 통합한다.

#### ADR-4: 한영전환 표준화 (`TISSelectInputSource` · `F19` · `75ms sleep` 완전 폐기)

- **결정**:
  - `OSXKeyState::cycleInputSource`, `TISSelectInputSource`, `TISSetInputMethodKeyboardLayoutOverride`, `F19` 인터셉트, 75ms 고정 대기, 구름 `CFPreferences` 조회 코드를 **모두 폐기**한다.
  - 한영전환은 macOS가 물리 키보드에서 받는 것과 동일한 **표준 USB HID Usage**로만 수행한다.
- **후보 비교(Phase 0 실측으로 최종 1종 확정)**:
  - `Caps Lock` (`0x39`) — macOS 시스템 기본 한영전환 경로
  - `Control + Space` (`LeftControl` + `0x2C`) — macOS 전통 입력 소스 전환 단축키
  - `LANG1` (`0x90`, 한/영) / `LANG2` (`0x91`, 한자·영문) — USB HID 표준 언어 키
  - 구름 사용자 지정 물리 키코드(예: `Right Command` 단독 탭 등, 단 구름 내부 패치 없이 설정값만 사용)
- **합격 판정 기준**: 메뉴바 입력 소스 아이콘 변화가 아니라, **실제 포그라운드 입력 필드에 삽입/조합/커밋되는 문자열**로만 성공을 판정한다.

#### ADR-5: `keystitch-remap` 송신 측 배치 및 상태 안전성

- **결정**: 리맵 로직을 수신 측(macOS)이 아니라 **송신 측(Windows) `input-capture` 직후, `lan-mouse-proto` 직전**에 배치한다.
  - macOS는 이미 리맵된 표준 스캔코드 스트림만 수신하므로 백엔드가 단순해지고, 향후 Linux/다른 클라이언트로 확장해도 규칙이 일관된다.
- **계승 및 개선**:
  - 기존 [key-remaps.md](./key-remaps.md)의 규칙(`right_alt.alone`, `right_alt.hold`, `hangul.alone`, `hangul.hold`, `ctrl+c/v → cmd+c/v`, `print_screen → cmd+shift+4`)을 `config.toml`로 1:1 이식한다.
  - 기존 한계 개선:
    1. 좌/우 모디파이어 독립 구분(`left_ctrl`/`right_ctrl`, `left_alt`/`right_alt`, `left_super`/`right_super`)
    2. `tap_hold_timeout_ms` 설정화 (기본 `200ms`)
    3. Chord 규칙의 holdable 옵션 검토 (필요 시 `down/up` 유지)
  - 상태 안전성: 물리 키 집합(`active_physical`)과 발행 가상 키 집합(`active_virtual`)을 분리 추적하고, `ScreenLeave`·네트워크 단절·타이머 만료 시 반드시 **모든 가상 키 Release + macOS `All-Keys-Up` 빈 리포트**를 보장한다.

---

## 3. 컴포넌트별 상세 기술 설계

### 3.1 저장소 및 모듈 구조

- 기존 `keystitch-inputleap-stability` / `keystitch-gureum-recovered` 저장소는 **레거시 및 오디오 데몬 참조용으로 동결**한다(입력 관련 신규 패치 중단).
- `feschber/lan-mouse`를 포크하여 신규 저장소 **`keystitch-lan-mouse`** 를 생성하고, `upstream` 리모트로 정기 동기화할 수 있게 변경 범위를 최소화한다.

```text
keystitch-lan-mouse/
├── crates/ (또는 기존 workspace 구조 유지)
│   ├── input-event/               # scancode.rs (한국어 키/LANG1/LANG2 매핑 보강 확인)
│   ├── input-capture/             # Windows WH_KEYBOARD_LL/WH_MOUSE_LL 보강 + bounce guard
│   ├── input-emulation/
│   │   └── src/macos_vhid.rs      # [신규] Virtual HID 키보드 백엔드 (Direct / IPC 모드)
│   ├── keystitch-remap/           # [신규] 플랫폼 독립 리맵 상태 머신 + 단위 테스트
│   └── keystitch-vhid-helper/     # [신규] macOS root LaunchDaemon (UDS ↔ Karabiner Daemon)
├── src/                           # lan-mouse 코어 (송신 파이프라인에 keystitch-remap 삽입)
└── config/keystitch.example.toml  # Windows/macOS 통합 설정 예시
```

### 3.2 Windows `input-capture` 보강 사항

1. **한국어 103/106키보드 스캔코드 정규화 및 진단 로그**
   - 물리 `Right Alt` / `한/영` 키는 Windows 키보드 레이아웃과 드라이버에 따라 아래 조합으로 들어올 수 있다.
     - `VK_HANGUL` (`0x15`) + `scanCode 0x38` / `0xE038` / `0x00F2`
     - `VK_RMENU` (`0xA5`) + `scanCode 0x38` (`LLKHF_EXTENDED` 포함 → `0xE038`)
     - `VK_HANJA` (`0x19`) / `VK_RCONTROL` 등 한자 키 계열
   - `--debug-keys` 옵션을 두어 `(vkCode, scanCode, flags, LLKHF_EXTENDED, injected)`를 로그로 출력하고, 실물 키보드에서 정확히 어떤 조합이 발생하는지 확인한 뒤 정규화 테이블에 고정한다.
   - `VK_RMENU`와 같이 Windows가 가짜 `VK_LCONTROL`을 함께 주입하는 경우(`AltGr` 시퀀스)를 필터링/정규화한다.
2. **마우스 사이드 버튼 전달**
   - `WH_MOUSE_LL`에서 `WM_XBUTTONDOWN`/`WM_XBUTTONUP`의 `GET_XBUTTON_WPARAM(mouseData)` (`XBUTTON1`, `XBUTTON2`)가 `input-event` 및 macOS `CGEvent` 뒤로가기/앞으로가기 버튼(`button 3/4`)으로 정확히 전달되는지 검증한다.
   - 마우스 드라이버가 사이드 버튼을 브라우저 키로 치환하는 경우도 진단 로그로 구별한다.
3. **화면 경계 즉시 반송 방지 (Bounce Guard)**
   - 화면 전환 직후 `250ms`(설정 가능) 동안 반대 방향 잔여 델타로 직전 화면에 즉시 되돌아가는 현상을 억제한다. 전환 진입 자체를 지연시키지는 않으며, 경과 후 의도적인 복귀는 정상 허용한다.

### 3.3 `keystitch-remap` 설계 및 `config.toml` 예시

- **상태 머신 원칙**:
  - `active_physical: BTreeSet<Scancode>` — 현재 Windows에서 실제로 눌린 키 집합
  - `active_virtual: BTreeSet<Scancode>` — 현재 원격(macOS)으로 KeyDown을 발행해 둔 가상 키 집합
  - `pending_tap: Option<PendingTapHold>` — `.alone`/`.hold` 판정 대기 중인 키와 만료 시각(`Instant`)
  - 규칙은 **1회만 적용(비체이닝)** 하여 무한 루프를 방지한다.
  - `ScreenLeave` 또는 연결 끊김 이벤트 수신 시 `pending_tap`을 취소하고 `active_virtual` 전체에 대해 KeyUp을 생성한 뒤, 별도로 `ReleaseAll` 제어 신호를 송신한다.
- **설정 파일 예시 (`config.toml`)**:

```toml
[remap]
enabled = true
tap_hold_timeout_ms = 200
bounce_guard_ms = 250

[remap.targets.mac]
# 한국어 Windows 키보드: Right Alt가 Hangul(VK_HANGUL) 또는 RightAlt(0xE038)로 보고됨
# Phase 0 실측 결과에 따라 alone 값을 "caps_lock", "ctrl+space", "lang1" 중 하나로 확정
rules = [
  { kind = "tap_hold", from = "right_alt", alone = "lang1", hold = "right_super" },
  { kind = "tap_hold", from = "hangul",    alone = "lang1", hold = "right_super" },
  { kind = "chord",    from = "left_ctrl+c",    to = "left_super+c" },
  { kind = "chord",    from = "left_ctrl+v",    to = "left_super+v" },
  { kind = "chord",    from = "left_ctrl+x",    to = "left_super+x" },
  { kind = "chord",    from = "left_ctrl+z",    to = "left_super+z" },
  { kind = "chord",    from = "left_ctrl+a",    to = "left_super+a" },
  { kind = "chord",    from = "print_screen",   to = "left_super+left_shift+4" },
]
```

- **필수 단위 테스트 항목**:
  - `right_alt` 및 `hangul` 단독 탭 32회 연속(각 1회 Down/Up 쌍, 잔류 상태 없음)
  - 200ms 경과 후 타임아웃으로 `.hold`(`right_super`) 전환
  - 200ms 이내 타 키 입력 시 `.hold` 전환 후 타 키 입력 순서 보장(단독 탭 미발행)
  - `Shift`를 누른 상태에서 탭·리맵 수행 후 원래 `Shift` 상태 복원 및 최종 해제
  - `left_ctrl` vs `right_ctrl` 독립 구분 매칭
  - `ScreenLeave` 및 연결 끊김 시 `active_virtual` 완전 초기화 및 `ReleaseAll` 발행

### 3.4 macOS `macos_vhid` 백엔드 및 `keystitch-vhid-helper`

- **드라이버 요구사항**:
  - `Karabiner-DriverKit-VirtualHIDDevice` **v8.0.0 이상 (Client Protocol v7)** — macOS 26 (Tahoe) 호환.
  - 연동 방식:
    - **1순위**: Rust `karabiner-driverkit` 크레이트(`Psych3r/driverkit`, v0.4.x — Kanata에서 검증된 래퍼, Protocol v7 일치 여부 확인).
    - **대안**: 업스트림 `pqrs-org/Karabiner-DriverKit-VirtualHIDDevice` C++ 헤더 클라이언트(`examples/virtual-hid-device-service-client`)를 얇은 C++ FFI로 래핑.
  - macOS 시스템 확장 활성화 확인: `systemextensionsctl list`에서 `org.pqrs.Karabiner-DriverKit-VirtualHIDDevice`가 `[activated enabled]` 상태여야 한다.
- **스캔코드 → USB HID Usage Page `0x07` 변환 범위**:
  - 일반 문자/숫자/기호(`A`~`Z`, `1`~`0`, `-`, `=`, `[`, `]`, `\`, `;`, `'`, `` ` ``, `,`, `.`, `/`, `Space`, `Enter`, `Escape`, `Backspace`, `Tab`)
  - **8비트 좌/우 모디파이어 독립 비트마스크**: `LeftControl(0x01)`, `LeftShift(0x02)`, `LeftAlt(0x04)`, `LeftGUI/Command(0x08)`, `RightControl(0x10)`, `RightShift(0x20)`, `RightAlt/Option(0x40)`, `RightGUI/Command(0x80)`
  - 기능키 `F1`~`F20`, 내비게이션 키(`Insert`, `Home`, `PageUp`, `Delete`, `End`, `PageDown`, 방향키), 넘패드(`KP_0`~`KP_Enter`)
  - 언어/잠금 키: `CapsLock` (`0x39`), `LANG1/한영` (`0x90`), `LANG2/한자·영문` (`0x91`), 필요 시 `JIS Eisu`/`Kana`
  - 동시 입력: 최대 6KRO(또는 드라이버 지원 범위 내 Rollover 배열) 리포트 유지; 상태가 바뀔 때만 전체 키 스냅샷 리포트를 원자적으로 전송해 Down/Up 누락에도 일관성을 유지한다.
- **권한 분리 IPC (`keystitch-vhid-helper`)**:
  - `LaunchDaemon` plist: `/Library/LaunchDaemons/com.keystitch.vhid-helper.plist` (`KeepAlive`, `RunAtLoad`, root 소유)
  - 소켓 경로 예: `/var/run/keystitch-vhid.sock` (`LOCAL_PEERCRED`로 허용 UID 검증)
  - 메시지 프레임(고정 길이 바이너리):
    - `SetKeyboardReport { modifiers: u8, keys: [u16; 6] }`
    - `ReleaseAll {}`
    - `GetStatus {}` → `{ driver_ready: bool, protocol_version: u32 }`
    - `Ping {}` → `Pong {}`
- **안전장치 (Fail-safe)**:
  - `ScreenLeave` 수신, UDP Keepalive 타임아웃(예: 1.5s), `lan-mouse` IPC 소켓 EOF/단절 감지 시 헬퍼가 **즉시 빈 리포트(`modifiers=0, keys=[]`)를 전송**해 키 고착(stuck key)을 원천 차단한다.
  - macOS **Sleep/Wake** 후 `Karabiner-VirtualHIDDevice-Daemon` 재연결을 백오프 재시도하고 `virtual_hid_keyboard_ready`가 `true`가 될 때까지 입력을 큐에 쌓지 않고 드롭(혹은 완료 후 즉시 `ReleaseAll`로 동기화)한다.

### 3.5 클립보드 및 오디오 릴레이 전략

- **클립보드**:
  - `lan-mouse`의 별도 TCP/TLS 클립보드 채널을 사용한다. (macOS 클립보드 지원 성숙도는 Phase 3에서 집중 검증)
  - 텍스트·이미지 `1 MiB` / `10 MiB` 반복 복사, 전송 중 단절, 복사 직후 마우스/키보드 연타 시 DTLS/UDP 입력 지연 및 화면 튕김 여부를 측정한다.
  - 만약 `lan-mouse`의 macOS 클립보드 구현이 미흡할 경우, 입력과 분리된 기존 클립보드 페이싱 방식(또는 경량 클립보드 동기화 데몬)을 보완 옵션으로 둔다.
- **오디오 릴레이**:
  - [audio-relay.md](./audio-relay.md)의 `input-leap-audios`(CoreAudio + BlackHole 2ch) ↔ `input-leap-audiod`(WASAPI, UDP `24801`)를 **코드·프로세스·포트 모두 분리된 채 그대로 유지**한다.
  - Input Leap 포크를 동결할 때 오디오 데몬 빌드 타깃만 별도 실행/패키징 스크립트로 남겨 둔다.

---

## 4. 단계별 구현 로드맵 및 종료 조건

### Phase 0: Go/No-Go 기술 검증 게이트 (1~2일)

- **목표**: `lan-mouse` 코드를 건드리기 전에 핵심 가설(가상 HID 한글 조합·한영전환·모디파이어 결합)이 macOS 26 + Safari/구름 환경에서 성립하는지 먼저 증명한다.
- **작업**:
  1. `Karabiner-DriverKit-VirtualHIDDevice` v8.0.0+ 설치 및 `systemextensionsctl list` 활성화 확인.
  2. 초소형 standalone PoC CLI(`vhid-poc`, `sudo` 실행) 작성 — 표준 USB HID 리포트를 보내는 기능만 구현.
  3. 아래 3가지 핵심 항목을 실측:
     - **Safari 3종 필드**(주소창, `textarea`, `contenteditable`)에서 애플 두벌식 및 구름 1.13.2로 연속 한글 조합 시 자소 분리가 사라지는가?
     - **한영전환 후보 비교**(`Caps Lock 0x39`, `Control+Space`, `LANG1 0x90`, 구름 전용 키) 중 조합 중/비조합 상태에서 100% 일관되게 동작하는 키 확정.
     - **하이브리드 모디파이어 결합**: Virtual HID로 `Command`/`Shift`를 누른 상태에서 실제(또는 `CGEvent`) 마우스 클릭·드래그(`Cmd+클릭`, `Shift+드래그`)가 정상 동작하는가?
- **종료 조건 (Go/No-Go)**:
  - **Go**: Safari 3종 필드 + 구름·애플 두벌식에서 자소 분리 0건, 한영전환 50회 연속 성공, 모디파이어+마우스 결합 확인(또는 `virtual_hid_pointing_report` 통합 필요 여부 확정).
  - **No-Go**: DriverKit 가상 HID에서도 동일 Safari/구름 결함이 재현되면 소프트웨어 KVM 투자 중단을 검토하고 하드웨어 HID(DeskHop/USB KVM) 전환으로 재기획한다.

### Phase 1: `lan-mouse` 포크 및 키보드 MVP (3~5일)

- **목표**: Windows ↔ macOS 간 실제 `lan-mouse` 연결 위에서 Virtual HID 키보드 입력을 end-to-end로 동작시킨다.
- **작업**:
  1. `feschber/lan-mouse` 포크 → `keystitch-lan-mouse` 구성 및 `upstream` 연결.
  2. Windows 호스트 + macOS 클라이언트 기본 연결(DTLS/UDP `4242`, 인증서 지문 신뢰) 및 마우스 경계 이동 확인.
  3. `input-emulation/src/macos_vhid.rs` 구현(초기에는 `sudo` 직접 접속 모드) + evdev → USB HID `0x07` 변환 테이블.
  4. `ScreenLeave` / 연결 끊김 시 `ReleaseAll` 안전장치 연동.
- **종료 조건**: 일반 타이핑, 한글 조합, 모디파이어(`Shift`, `Ctrl`, `Alt`, `Cmd`), 단절 후 키 고착 0건.

### Phase 2: Windows 한국어 키 보강 & `keystitch-remap` 이식 (3~4일)

- **목표**: 기존 KeyStitch의 모든 키 매핑 및 사용성 요구사항을 `lan-mouse` 파이프라인에 이식한다.
- **작업**:
  1. Windows `input-capture`에 `--debug-keys` 진단 로그, 한국어 키 정규화(`VK_HANGUL`, `0xE038`, `VK_HANJA`), `XBUTTON1`/`XBUTTON2`, Bounce Guard(`250ms`) 적용.
  2. `keystitch-remap` 크레이트 구현 및 `config.toml` 파서 연결.
  3. 단위 테스트 작성·통과 + 실제 워크로드 **24시간 실사용 검증**.
- **종료 조건**: 기존 `key-remaps.md`의 모든 시나리오 통과, 24시간 동안 한영전환/키 매핑 먹통 0건.

### Phase 3: 권한 분리 데몬화 & 무중단 전환 (3~5일)

- **목표**: 일상 운영 수준(일반 사용자 실행, 자동 시작, 절전 복구, 안전한 롤백)을 완성한다.
- **작업**:
  1. `keystitch-vhid-helper` root `LaunchDaemon` 구현 + `LOCAL_PEERCRED` UDS 인증 + `lan-mouse` IPC 모드 연결.
  2. Sleep/Wake 재연결, 로그인 시 자동 시작, 단일 인스턴스 보장(중복 클라이언트 방지).
  3. 대용량 클립보드(`1 MiB` / `10 MiB` 텍스트·이미지) 부하 테스트 및 입력 지연 확인.
  4. 전환 절차 문서화 및 기존 `/Applications/Input Leap Keymap.app` 백업·무중단 교체·롤백 리허설.
- **종료 조건**: `sudo` 없이 일반 사용자로 상시 구동, Sleep/Wake 5회 연속 자동 복구, 롤백 절차 1분 내 완료 가능.

### Phase 4 (선택): 정리 및 고도화

- Input Leap 포크 동결 태그 생성 및 오디오 데몬(`input-leap-audios`/`audiod`) 독립 패키징 정리.
- (Phase 0 결과 필요 시) 마우스 입력까지 `virtual_hid_pointing_report`로 통합.
- 필요 시 macOS 메뉴바 트레이 UI 추가 및 macOS → Windows 역방향 지원 검토.

---

## 5. 리스크 관리표 (Risk Register)

| 리스크 | 영향도 | 발생 징후 | 완화 및 대응 전략 |
| :--- | :---: | :--- | :--- |
| **기존 Karabiner-Elements와 충돌** | 높음 | Virtual HID 장치 중복/재매핑, 한영전환 이중 동작 | Phase 0 전 설치 여부 확인. 사용 시 `Karabiner-Elements`의 `Devices` 설정에서 KeyStitch 가상 키보드를 **Modify Events 비활성화** 대상으로 지정 |
| **Virtual HID 키보드 + `CGEvent` 마우스 모디파이어 불일치** | 높음 | `Cmd+클릭`, `Shift+드래그`가 일반 클릭으로 처리됨 | Phase 0 필수 게이트로 검증. 실패 시 Phase 1에서 `virtual_hid_pointing_report` 통합 경로로 즉시 전환 |
| **macOS 메이저 업데이트 시 DriverKit 프로토콜 변경** | 중간 | 업그레이드 후 소켓 핸드셰이크 실패(`connect_failed` / 버전 불일치) | `Karabiner-DriverKit-VirtualHIDDevice` 패키지와 `karabiner-driverkit` 크레이트 버전을 고정·명시하고, 헬퍼가 `protocol_version` 불일치를 명확히 로깅 및 경고 |
| **`lan-mouse` macOS 클립보드 성숙도 부족** | 중간 | 이미지/대용량 복사 누락, 특정 포맷 깨짐 | Phase 3 부하 테스트로 조기 판정. 부족할 경우 입력 채널을 건드리지 않고 클립보드 전용 보조 동기화 도구/패치로 분리 대응 |
| **Windows 한국어 키보드 `Right Alt` 스캔코드 편차** | 중간 | 키보드/레이아웃 전환 시 한영 키가 무반응이거나 `Alt`로 동작 | Windows `input-capture` 진단 모드(`--debug-keys`)로 실제 `(vkCode, scanCode, flags)` 기록 후 `hangul`/`right_alt` 모두 정규화 |
| **UDP 패킷 유실로 `KeyUp` 누락 (Stuck Key)** | 높음 | 특정 문자·모디파이어가 계속 눌린 채 반복 입력됨 | 델타 이벤트가 아닌 **전체 키 상태 스냅샷(modifiers + pressed keys)** 전송 + Keepalive 타임아웃/단절/`ScreenLeave` 시 헬퍼 측 `ReleaseAll` 강제 전송 |
| **root `LaunchDaemon` IPC 보안/권한 오용** | 낮음 | 타 사용자/프로세스가 키 입력 주입 시도 | UDS 퍼미션 제한 + `LOCAL_PEERCRED` UID 검증 + 허용 명령어를 최소 4종으로 고정 |

---

## 6. 검증 매트릭스 (Verification & Acceptance Matrix)

### 6.1 한글 조합 및 한영전환 매트릭스 (Phase 0 & Phase 2 필수)

모든 셀은 메뉴바 표시가 아니라 **실제 입력 필드에 찍힌 조합/커밋 문자열**을 기준으로 평가한다.

| 대상 앱 / 필드 | 입력기 | 비조합 한영전환 | 조합 중 한영전환 | 빠른 연타 (50회) | 합격 기준 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Safari 주소창 | 애플 두벌식 / 구름 1.13.2 | [ ] | [ ] | [ ] | 자소 분리 0건, 첫 글자 누락 0건 |
| Safari `textarea` | 애플 두벌식 / 구름 1.13.2 | [ ] | [ ] | [ ] | 자소 분리 0건, 전환 직후 즉시 의도 언어 입력 |
| Safari `contenteditable` | 애플 두벌식 / 구름 1.13.2 | [ ] | [ ] | [ ] | 자소 분리 0건, 주소창 복귀 우회 불필요 |
| Chrome (주소창/웹 필드) | 애플 두벌식 / 구름 1.13.2 | [ ] | [ ] | [ ] | 기존 동작 회귀 없음 |
| TextEdit (네이티브) | 애플 두벌식 / 구름 1.13.2 | [ ] | [ ] | [ ] | 조합/커밋 정상 |
| Terminal | 애플 두벌식 / 구름 1.13.2 | [ ] | [ ] | [ ] | 영문 단축키·한글 입력 정상 |
| 비밀번호 입력창 (Secure Input) | 영문 (자동 전환 포함) | [ ] | - | - | 차단/먹통 없이 입력 가능 |

### 6.2 기능 및 안정성 매트릭스 (Phase 1 ~ Phase 3 필수)

| 시나리오 | 테스트 조건 | 합격 기준 |
| :--- | :--- | :--- |
| Tap-Hold (`right_alt` / `hangul`) | 단독 탭 32회 + 200ms 홀드 + 타키 조합 | 탭 시 한영전환 정확히 1회, 홀드 시 `right_super` 동작, 잔류 상태 없음 |
| Chord 리맵 | `Ctrl+C/V/X/Z/A`, `PrintScreen` | macOS `Cmd+C/V/X/Z/A`, `Cmd+Shift+4`로 동작 |
| 모디파이어 + 마우스 | `Cmd+클릭`, `Shift+드래그`, `Option+스크롤` | 물리 키보드와 동일하게 결합 동작 (실패 시 pointing 통합) |
| 마우스 사이드 버튼 | `XBUTTON1` / `XBUTTON2` (Safari/Chrome) | 뒤로가기 / 앞으로가기 정상 동작 |
| 화면 경계 전환 | 다양한 속도로 20회 왕복 | 의도치 않은 즉시 복귀(튕김) 0건 |
| 대용량 클립보드 | `1 MiB` / `10 MiB` 텍스트·이미지 복사 중 입력 | 마우스/키보드 끊김·화면 튕김 없음, 수신 데이터 무결성 |
| Sleep / Wake | macOS 절전 5회 반복 | 깨어난 뒤 10초 내 자동 재연결 및 키보드 정상 동작 |
| 네트워크 단절 / 강제 종료 | 키를 누른 상태에서 연결 끊기 | 2초 내 `ReleaseAll` 동작으로 키 고착 0건 |
| 오디오 공존 | `input-leap-audios`/`audiod` 동시 실행 | 입력 전환/재연결 중 오디오 프로세스 무영향 |

---

## 7. 착수 전 확정 필요 사항 (Open Questions)

Phase 0을 시작하기 전에 아래 4가지를 확정해야 한다.

1. **기존 `Karabiner-Elements` 사용 여부**: 현재 Mac에 이미 설치되어 있는지, 있다면 어떤 키를 매핑 중인지 확인 (가상 키보드 충돌 방지 및 드라이버 버전 일치 확인).
2. **주력 한글 입력기 및 선호 한영전환 키**: Phase 0 이후 일상 사용 기준을 **애플 두벌식**과 **구름 1.13.2** 중 무엇으로 둘지, 한영전환 물리 키는 `Right Alt` 단독 탭 외에 선호하는 키(`Caps Lock`, `Ctrl+Space` 등)가 있는지 결정.
3. **macOS → Windows 역방향 제어 필요 여부**: 당장 1차 범위에서 제외하고 Windows → macOS 단방향에 집중할지, 역방향도 일정에 포함할지 확정.
4. **오디오 릴레이 독립 유지 동의 여부**: `input-leap-audios` / `input-leap-audiod` (AOO/Opus, UDP `24801`)를 `lan-mouse`와 통합하지 않고 별도 데몬으로 유지하는 데 동의하는지 확인.
