# 화면 아키텍처

> 제품의 주요 화면과 화면 간 정보 구조를 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 주요 화면

### Now Playing 메인 화면
- 현재 소스 앱과 연결 상태
- 앨범 아트, 곡 제목, 아티스트, 앨범
- 재생 상태 및 지원되는 경우 진행 시간
- Glass Player와 Mini/Expandable Player
- 가사 진입 및 시각화 진입

### Floating Island
- Idle / Compact / Expanded / Lyrics / Artwork Focus 표시
- 세부 상태와 상호작용은 [05-floating-island.md](05-floating-island.md) 참조

### Lyrics Studio
- 가사 검색·표시·동기화 상태
- 표현 모드 선택
- 글꼴·크기·간격·색상·애니메이션 설정
- 세부 동작은 [07-lyrics-system.md](07-lyrics-system.md) 참조

### Visualizer / Live Wallpaper Studio
- 시각화 프리셋 및 씬 선택
- 오디오 반응 강도와 주파수 대역 설정
- 미리보기, 성능 프리셋, Energy Saver
- 플랫폼이 지원하는 경우 배경화면 적용 및 녹화/내보내기

### Library & History
- 최근 재생
- 즐겨찾기
- 감상 기록
- 아티스트/앨범 정보
- 기본 청취 통계

### Settings
- 11개 설정 카테고리
- 미구현 기능은 Planned/Unavailable로 표시
- 상세 항목은 [12-settings.md](12-settings.md) 참조

## 탐색 원칙

- Now Playing을 기본 진입점으로 둔다.
- 자주 쓰는 재생·가사·시각화 동작은 깊은 메뉴에 숨기지 않는다.
- 설정은 기능 영역별로 그룹화하고 현재 상태 및 플랫폼 제한을 설명한다.
- 작은 화면에서는 패널을 겹쳐 표시하기보다 단계적으로 탐색하도록 한다.
