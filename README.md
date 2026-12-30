# GAWBI Lab

김광빈의 로보틱스 연구 포트폴리오 사이트입니다. 프로젝트를 연구소 관제실 화면처럼 보여 줍니다.
주소는 https://gawbi.github.io/lab/ 입니다.

```bash
npm install
npm run dev      # http://localhost:5173
npm run build
```

## 구성

화면은 네 부분입니다.

- 01 Hero: Open Duck Mini v2가 기록된 MuJoCo 보행 롤아웃으로 걷습니다. 커서를 따라가는 센서 스캔 빔이 부품과 관절 각도를 읽습니다.
- 02 Systems: 프로젝트 18개를 시스템 모듈로 보여 줍니다. 상태 필터가 있고, 모듈마다 문제, 아키텍처, 실험, 결과, 한계를 적은 인스펙터가 열립니다.
- 03 Research: 롤아웃 관절 텔레메트리, G1 보상 어블레이션(± 표준편차, seed 매트릭스), 학습 곡선, 영상 피드, 가설, 실패 기록입니다.
- 04 System Log: 상태, 스택, 결정 기록, 배운 점을 터미널 로그 모양으로 보여 줍니다.

## 표기 규칙

- 상태는 `COMPLETED`, `IN PROGRESS`, `PLANNED`, `PRIVATE` 네 가지입니다.
- 데이터 출처는 다섯 가지입니다. `SIM`은 시뮬레이션, `ROLLOUT`은 기록된 롤아웃, `BENCH`는 실제 컴퓨터 측정, `DATASET`은 데이터셋 평가, `REAL`은 실물에서 잰 값입니다. `REAL`은 PlugBot의 실물 로봇팔 기록, 실차 자율주행 기록, WABBIT의 실물 시연에 붙어 있습니다.
- 모든 문구와 수치는 `src/data.ts` 한 곳에 있고, 각 저장소의 README, 노트, 기록 파일에서 가져왔습니다.
  검증되지 않은 결과는 넣지 않고 `PLANNED` 또는 빈 슬롯으로 둡니다.

## 한계

- G1 보상 어블레이션은 seed 1개(42) 결과입니다. seed 43, 44는 `PLANNED`로 표시돼 있습니다. 화면의 ± 표준편차는 한 학습 안의 흔들림이고 seed 사이의 차이가 아닙니다.

## 데이터

- `public/robot/duck.{json,bin}`: `scripts/export_robot.py`로 만든 로봇 메시와 4.87초 보행 반복 (Open Duck Mini, Apache-2.0)
- `public/data/rollout.json`: 같은 롤아웃의 13초 전체 관절 각도, 몸통 높이, 기울기
- `public/plots/g1-learning-curves.jpg`: robotics-rl-study day5 원본 그래프

상상부기 캐릭터, 로고, 캠퍼스 사진 © 한성대학교.

## 배포

`.github/workflows/deploy.yml`이 `main` 푸시 때 GitHub Pages로 배포합니다. 저장소 이름이 `lab`이면 주소는 `https://gawbi.github.io/lab/`입니다.
