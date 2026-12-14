# RunTempo

![RunTempo - 발걸음의 박자에 맞는 음악](banner.png)

달리는 속도(케이던스)에 맞는 음악을 추천하는 러닝 앱입니다.
러닝 중 케이던스(분당 걸음 수)에 맞는 음악을 추천하는 모바일 러닝 앱입니다.
엄선한 인기곡 목록의 BPM을 한 번만 조회해 자체 데이터베이스에 저장하고, 사용자에게는 그 데이터베이스에서 곡을 제공합니다(사용자별 API 호출 없음). 현재 개발 중이며 아직 출시되지 않았습니다.

## 이렇게 동작합니다

![박자 정하기, 곡 고르기, 속도 맞추기 세 단계](how-it-works.png)

두 가지 방식으로 박자를 정할 수 있습니다.

- **측정 모드:** 달리는 동안의 걸음 박자(케이던스)를 기록해 내 템포를 찾고, 그 템포에 맞는 곡을 추천합니다.
- **직접 선택 모드:** BPM을 직접 고릅니다. 느리게 느껴지면 버튼으로 5 BPM 올리고, 빠르게 느껴지면 5 BPM 내립니다.

## English

A mobile running app that recommends music matching the runner's cadence (steps per minute).
It looks up the BPM of a curated list of popular songs once, stores the results in its own database,
and serves users from that database (no per-user API calls).
The project is in development and not yet released.
A backlink to GetSongBPM.com is included in the project README.

## Data

BPM data by [GetSongBPM](https://getsongbpm.com)
