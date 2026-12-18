# 플랫폼 및 기술 아키텍처

> 공통 모듈과 플랫폼별 어댑터, 기술 후보를 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 6. 기술 아키텍처

### 6.1 핵심 데이터 채널

**Now Playing Metadata Channel**
- Track title
- Artist
- Album
- Artwork
- Playback state
- Position/duration when available
- Source application

**Audio Signal Channel**
- PCM samples where permitted
- FFT
- Bass / Mid / Treble
- RMS / Peak
- Beat-related features

두 채널은 별도 권한과 별도 플랫폼 API를 사용한다. 메타데이터를 읽을 수 있다는 사실이 원시 오디오를 읽을 수 있다는 뜻은 아니다.

### 6.2 권장 모듈
- NowPlayingManager
- AudioSignalManager
- LyricsManager
- ArtworkColorExtractor
- PlayerManager
- FloatingIslandManager
- IslandStateMachine
- IslandInteractionManager
- IslandAnimationEngine
- VisualizerEngine
- WallpaperEngine
- DisplayManager
- SettingsManager
- LibraryManager
- PlatformAdapter

Floating Island는 자체적으로 음악 감지기를 중복 생성하지 않는다. NowPlayingManager와 AudioSignalManager가 제공하는 데이터와 이벤트를 구독한다.

### 6.3 기존 코드 재사용
현재 프로젝트에 존재한다고 보고된 모듈은 실제 저장소에서 다시 확인한 뒤 재사용한다.
- `src/motif/core/analysisMath.ts`
- `src/motif/core/color.ts`
- `src/motif/platform/web/analysis.ts`
- `src/motif/platform/web/metadata.ts`
- 기존 PlayerProvider 및 AudioAnalysisAdapter

파일 경로와 구현 상태가 실제 저장소와 다르면 이 문서보다 현재 코드를 우선하고 차이를 보고한다.

---


## 기술 참고 자료

- Tauri 2: https://v2.tauri.app/
- React: https://react.dev/
- Rust: https://www.rust-lang.org/
- Three.js: https://threejs.org/docs/
- Web Audio API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API
- LRCLIB: https://lrclib.net/

기술 선택은 현재 저장소, 빌드 환경, 유지보수성, 플랫폼 지원성에 근거해 확정한다. 이 문서의 후보를 근거 없이 이미 구현된 기술로 취급하지 않는다.
