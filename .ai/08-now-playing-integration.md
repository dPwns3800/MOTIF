# Now Playing 통합

> 외부 미디어 세션의 메타데이터 감지와 재생 컨트롤 연동을 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 메타데이터 채널

수집 가능한 항목(플랫폼과 소스 앱이 허용하는 범위):
- Track title
- Artist
- Album
- Artwork
- Playback state
- Position/duration when available
- Source application

## 동작 요구사항

- 호환되는 외부 미디어 세션 자동 감지
- 세션 변경 및 곡 변경 이벤트 처리
- 재생/일시정지 상태 표시
- 소스 앱 이름과 연결 상태 표시
- Idle / Unsupported / Demo 상태 구분
- 컨트롤은 미디어 세션이 실제로 지원하는 동작만 노출
- Seek 및 진행률은 소스가 제공하고 탐색을 지원할 때만 활성화

## 아키텍처

NowPlayingManager가 플랫폼 어댑터를 통해 메타데이터와 세션 이벤트를 제공한다. Player, Floating Island, Lyrics 등은 이 공통 상태를 구독하며 각자 별도 감지기를 중복 구현하지 않는다.

## 중요 구분

Now Playing 메타데이터 접근은 원시 PCM 오디오 접근을 의미하지 않는다. 오디오 분석 경로는 [09-audio-analysis.md](09-audio-analysis.md)에 정의한다.
