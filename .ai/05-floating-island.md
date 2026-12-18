# Floating Island 명세

> Floating Island의 상태 모델, 표시 모드, 상호작용과 설정을 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 4. Floating Island 상세 명세

### 4.1 상태 모델

서로 다른 의미의 상태를 하나의 순차 상태 머신으로 섞지 않는다. 다음 네 차원을 독립적으로 관리한다.

**Media State**
- Idle
- Playing
- Paused

**Presentation State**
- Compact
- Expanded
- Lyrics
- Artwork Focus

**Interaction State**
- Locked
- Unlocked

**Overlay State**
- Notification Visible
- Notification Hidden

Locked는 화면 표시 모드를 대체하지 않는다. 현재 Presentation State를 유지하는 별도 인터랙션 속성이다. Notification은 기존 화면을 일시적으로 덮는 레이어다.

### 4.2 표시 모드

**Idle**
- 작고 절제된 Pill
- MOTIF 표식 또는 은은한 정적 표시
- 불필요한 빈 플레이어 패널을 표시하지 않음

**Compact**
- 앨범 썸네일
- 곡 제목 및 아티스트 일부
- 미니 재생 표시
- 선택적 가사 한 줄

**Expanded**
- 큰 앨범 아트
- 곡 제목, 아티스트, 앨범, 소스 앱
- 이전/재생/일시정지/다음 컨트롤(지원되는 경우)
- 진행 표시 및 탐색(지원되는 경우)
- 현재 가사와 다음 줄 미리보기

**Lyrics**
- 현재 줄 중심의 가사 화면
- 시간 데이터가 있을 때 단어 단위 강조
- 이전/다음 줄과 스타일 설정

**Artwork Focus**
- 대형 앨범 아트
- 앨범 색상 기반 Ambient Glow
- 절제된 깊이감과 전환 효과

### 4.3 인터랙션
- Hover: 미리보기 또는 확장
- Click: Compact/Expanded 전환
- Click outside: 잠금 해제 상태에서 축소
- Drag: 허용된 환경에서 위치 이동
- Lock: 현재 표시 모드 고정
- Escape: 축소 또는 닫기
- 앨범 아트 클릭: Artwork Focus
- 가사 클릭: Lyrics
- 진행 막대: 소스가 탐색을 지원할 때만 Seek
- 키보드 단축키는 설정 가능하며 다른 앱의 키보드 포커스를 빼앗지 않음

### 4.4 크기와 애니메이션
- 크기는 고정된 단일 숫자보다 상태별 토큰으로 관리
- Collapsed/Expanded 규격은 디스플레이 DPI와 화면 크기에 맞게 조정
- 스프링 기반 확장, 페이드, 앨범 아트 크로스페이드
- 레이아웃 점프 방지
- Idle에서 불필요한 requestAnimationFrame 루프 중지
- 애니메이션 종료 시 타이머·리스너·리소스 정리

### 4.5 설정
- Enable/Disable
- 위치와 정렬
- Compact/Expanded 크기
- Hover 활성화 및 지연
- 자동 축소 시간
- Lock 동작
- 투명도와 블러
- 앨범 아트 크기
- Glow 강도
- Waveform 표시
- 가사 미리보기
- 진행 막대 표시
- 전체 화면 동작
- 모니터별 동작
- 키보드 단축키

---
