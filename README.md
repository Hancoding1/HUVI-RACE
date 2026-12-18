# HUVI RACE · 휴비레이스

MoTeC LD 주행 데이터 분석 프로그램입니다. 시작 화면에서 LD 파일 열기 또는 데모 실행을 선택합니다. 왼쪽 위 로고를 누르면 작업을 유지한 채 시작 화면으로 돌아갑니다.

2026-12-18 · 자체 개발 프로그램의 명칭을 Racing Analyzer(LD Telemetry Viewer)에서 HUVI RACE로 변경하고 체크기 애니메이션이 있는 시작 화면, 분석 메뉴, 아이콘을 수정했습니다. 설치판은 별도 앱으로 구성되어 기존 설정이 자동 이전되지 않습니다.

## Features

- Lap and sector selection with time and course-distance comparisons
- Multi-channel overlays, XY plots, and G-G diagrams
- GPS/RTK track review and synchronized video comparison
- Tire sensor visualization and configurable percentile bands
- Session conditions and vehicle setup records
- Detachable windows and reusable workspaces

## Getting started

1. Add your LD files.
2. Expand a session and select the laps to review.
3. Add channels and choose a time, distance, or XY axis.
4. Select a course section to review a corner or sequence.
5. Enter session conditions and vehicle setup beside the file name.
6. Open the tire or video view as needed.

Video and RTK views require matching files and valid synchronization information. Video mappings may need to be relinked on another computer.

## Updating

Close the application before installing an update. Keep your LD files and their `.analysis.json` files. Use the same Windows account to retain local settings. Changed file paths or drive letters may require relinking. Back up important analysis records before updating.

## Development

See [DEVELOPMENT.md](DEVELOPMENT.md) for the source layout and build instructions.
