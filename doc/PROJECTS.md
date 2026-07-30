# 여러 프로젝트 관리하기 — 어떻게 구분해서 빌드/업로드/수정하나

> 작성일: 2026-07-31. 이 저장소(LilyGO T-Display-S3 공식 예제 모음)에 직접 만든 커스텀 대시보드 프로그램들을 위한 안내. 벤더 원본 예제(`examples/` 아래 나머지 폴더들)는 다루지 않는다.

## 지금 만든 프로그램들

| 프로젝트 | 대상 보드 | 화면 | 내용 | 폴더 |
|---|---|---|---|---|
| **WeatherClock** | LilyGO T-Display-S3 (ESP32-S3, 병렬 ST7789 170×320) | 좌/우 2분할 | Wi-Fi 시계 + 도시별 날씨 | `examples/WeatherClock/` |
| **StockTicker** | LilyGO T-Display-S3 (ESP32-S3, 병렬 ST7789 170×320) | 슬라이드 순환 | 환율 3종 + 국내 종목 15종 + 서울 날씨 | `examples/StockTicker/` |
| **ESP32-2432S028R-Dashboard** | ESP32-2432S028R "CYD" (SPI ILI9341 320×240, 저항식 터치) | 카드형 3페이지 + 터치 | 서울 날씨 + 환율 4종 + 국내 증시 20+종목, 장 구분 자동 판정, 터치로 페이지 전환/종목 추가/KRX·NXT 전환 | `examples/ESP32-2432S028R-Dashboard/` |
| **ST7789-225-Dashboard** | 범용 ESP32-WROOM-32 + 2.25" ST7789 SPI TFT(76×284, 터치 없음) | 한 항목씩 순환 | 위와 같은 데이터(시각 포함) + BOOT 버튼으로 조작 | `examples/ST7789-225-Dashboard/` |

각 프로젝트의 자세한 사용법은 해당 폴더의 `docs/guide/` 문서를 참고. (WeatherClock/StockTicker는 `docs/guide/setup.md` 또는 `README.md`, 나머지 둘은 `docs/guide/setup.md`.)

## 하나만 골라서 빌드/업로드하는 법

이 저장소는 `platformio.ini` 하나로 모든 프로젝트를 관리한다. 핵심은 `src_dir = examples/${platformio.default_envs}` — 즉 **`default_envs` 값이 곧 어느 폴더를 빌드할지 결정**한다.

### 방법 A — `platformio.ini`에서 기본값 지정 (평소엔 이 방법 추천)

`platformio.ini` 맨 위 `[platformio]` 섹션에 모든 프로젝트 이름이 주석(`; `) 처리된 채로 나열되어 있다:

```ini
; default_envs = WeatherClock
; default_envs = StockTicker
; default_envs = ESP32-2432S028R-Dashboard
; default_envs = ST7789-225-Dashboard
```

**딱 하나만** 골라서 앞의 `; `을 지우고, 나머지는 계속 주석 처리된 채로 둔다. 이 상태에서:

```bash
pio run -t upload          # 활성화된 프로젝트를 빌드+업로드
pio run                    # 빌드만
```

VSCode PlatformIO 확장을 쓴다면 상태 표시줄 하단의 환경 이름을 클릭해서 같은 방식으로 고를 수도 있다.

**주의**: 두 줄 이상 동시에 주석을 풀면 안 된다(`default_envs`는 한 값만 유효). 다른 프로젝트로 바꿀 땐 지금 켜져 있는 줄을 다시 주석 처리하고 원하는 줄만 풀 것.

### 방법 B — `-e` 플래그로 매번 지정 (실수 방지, 여러 프로젝트 오갈 때 추천)

`platformio.ini`는 전부 주석 처리된 중립 상태로 그대로 두고, 명령마다 `-e <환경이름>`을 붙인다:

```bash
pio run -e WeatherClock -t upload
pio run -e StockTicker -t upload
pio run -e ESP32-2432S028R-Dashboard -t upload
pio run -e ST7789-225-Dashboard -t upload
```

이 방법은 `platformio.ini`를 안 건드리니 여러 프로젝트를 번갈아 만질 때 헷갈릴 일이 없다. 이 저장소에 새 프로젝트를 추가할 때마다 실제로 이 방법을 써왔다(빌드 확인 후엔 항상 `default_envs`를 중립 상태로 되돌려둠).

### 보드가 여러 개 연결되어 있을 때

USB 포트를 확인하고(`pio device list` 또는 `ls /dev/cu.*`), 업로드 포트를 명시하면 엉뚱한 보드에 올라가는 걸 막을 수 있다:

```bash
pio run -e ESP32-2432S028R-Dashboard -t upload --upload-port /dev/cu.usbserial-XXXX
```

## 각 프로그램을 수정하려면 — 어디를 고치나

| 바꾸고 싶은 것 | 고칠 파일 |
|---|---|
| 동작/화면 로직 (레이아웃, 갱신 주기, 버튼 동작 등) | `examples/<프로젝트>/<프로젝트>.ino` |
| 종목 코드/이름, 통화, 날씨 문구 등 **한글 단어·숫자 글꼴** | `examples/<프로젝트>/tools/gen_assets.py` 수정 → `python3 tools/gen_assets.py` 재실행(PIL+나눔고딕 ExtraBold 필요) → `assets.h`가 새로 생성됨 → 다시 빌드/업로드 |
| 하드웨어 핀 배치 | `examples/<프로젝트>/pin_config.h` (모든 프로젝트 공통) + CYD 프로젝트는 추가로 `platformio.ini`의 해당 `[env:...]` 블록 `build_flags`(TFT_eSPI 핀은 여기서 지정됨) |
| Wi-Fi/추가종목 등 저장된 설정 초기화 | 코드 재업로드가 아니라 **보드의 BOOT 버튼을 3초 이상 홀드**(모든 프로젝트 공통) — NVS에 저장된 값만 지워짐, 재업로드는 필요 없음 |

`assets.h`는 **자동 생성 파일이라 직접 손으로 고치지 않는다** — 항상 `gen_assets.py`를 고치고 재실행할 것.

## 서로 다른 그래픽 라이브러리를 쓴다는 점 주의

| 프로젝트 | 그래픽 라이브러리 | 이유 |
|---|---|---|
| WeatherClock, StockTicker | TFT_eSPI (병렬 버스, T-Display-S3 전용 벤더 설정) | LilyGO 보드 내장 디스플레이 |
| ESP32-2432S028R-Dashboard | TFT_eSPI (SPI, build_flags로 직접 구성) | CYD 보드 표준 |
| ST7789-225-Dashboard | Adafruit_GFX + Adafruit ST7735/ST7789 | 이 76×284 패널의 오프셋 지원이 TFT_eSPI엔 아직 정식 반영 전이라(2026-07-31 기준) 선택 |

`lib/TFT_eSPI`는 **저장소 전체가 공유**하는 폴더라 함부로 고치면 안 된다(다른 프로젝트가 다 같이 영향받음) — CYD/ST7789 프로젝트가 필요한 설정은 전부 `platformio.ini`의 `build_flags`나 라이브러리 자체 API(Adafruit는 `setColRowStart` 등)로 해결했지, 공유 라이브러리 파일을 수정하지 않았다.

## 더 보기

- [ESP32-2432S028R-Dashboard 사용 설명서](guide/setup.md)
- [ST7789-225-Dashboard 사용 설명서](guide/st7789-setup.md)
- [ESP32-2432S028R-Dashboard 공개 문서 사이트](https://peter-cho-70.github.io/cyd-dashboard-docs/)
