# 레퍼런스 및 경쟁 제품 분석

> 참고 제품의 관찰 가능한 특징과 MOTIF에 적용할 디자인 방향을 정리한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 2. 제품 참고 앱 및 디자인 방향

MOTIF는 다음 제품들의 디자인 철학과 기능 범위를 참고하되, 독자적인 디자인 시스템을 구축한다.

### Needle
참고 방향:
- 앨범 아트 중심의 음악 경험
- 프리미엄 플레이어 프레젠테이션
- 가사 스타일과 음악 시각 효과
- 미니 플레이어 및 데스크톱 경험

자료:
- https://needlemac.com/
- https://needlemac.com/changelog.html

### iBaila
참고 방향:
- Glass Player
- Cover Flow 및 앨범 아트 인터랙션
- Edge Lighting과 앰비언트 효과
- 음악 재생에 연동되는 시각적 경험

자료:
- https://yomilly.com/ibaila

### VoxelWall / VoxelVerse
참고 방향:
- GPU 기반 실시간 3D 씬
- 음악 주파수에 반응하는 오브젝트
- 씬 라이브러리와 사용자 정의 반응
- 가사 및 몰입형 시각화

자료:
- https://voxelwall.app/
- https://voxelwall.app/engine
- https://voxelwall.app/verse

### 통합 디자인 언어
- 짙은 차콜/블랙 기반의 프리미엄 인터페이스
- 정교한 글래스모피즘과 적절한 배경 블러
- 큰 앨범 아트와 앨범 색상 기반 포인트 컬러
- 부드럽고 절제된 스프링 애니메이션
- 명확한 타이포그래피와 정보 위계
- 필요할 때만 드러나는 컨트롤
- 과도한 네온, 장식용 카드 나열, 일반 관리자 대시보드 스타일 지양
- 반응형 레이아웃과 안전 영역 준수

---


## 5. 오픈소스 구현 참고 자료

아래 저장소는 구현 패턴을 조사하기 위한 참고 자료다. 현재 브랜치, 소스 구조, 라이선스, 의존성, 에셋 권리는 실제 재사용 시점에 다시 확인해야 한다. README나 과거 분석만으로 현재 구현 상태를 단정하지 않는다.

### Floating Island 참고 저장소
- TopNotch: https://github.com/ppiku4/topnotch
- Dynamic-Island-Windows: https://github.com/d4kw1n/Dynamic-Island-Windows
- CipherIsland: https://github.com/nikkisosa/cipherisland
- Sumi: https://github.com/Rateur/sumi
- Islet: https://github.com/goprocker/Islet
- Quiera Island: https://github.com/quierapro/quiera-island
- Crest: https://github.com/andrealo20/crest
- Nimbo: https://github.com/SergioLugoPM/windows-island

### 조사해야 할 항목
각 저장소에 대해:
1. 전체 디렉터리 구조
2. 프레임워크 및 언어
3. Island UI 컴포넌트 구조
4. 상태 관리 방식
5. 애니메이션 구현
6. 미디어 세션 연동 방식
7. 투명 창·항상 위·클릭스루 구현
8. 전체 화면 및 멀티 모니터 처리
9. 설정 저장 방식
10. 라이선스, 의존성, 외부 에셋 권리

**라이선스 주의:** 공개 저장소라고 해서 무조건 코드나 에셋을 복사할 수 있는 것은 아니다. 라이선스가 없거나 불명확한 저장소는 코드를 복사하지 않고 공개적으로 관찰 가능한 아이디어만 참고한다. MIT 등 허용 라이선스라도 저작권 및 라이선스 고지를 보존하고 호환성을 검토한다.

### 기술 문서
- Tauri 2: https://v2.tauri.app/
- Windows Global System Media Transport Controls: https://learn.microsoft.com/en-us/uwp/api/windows.media.control.globalsystemmediatransportcontrolsessionsmanager
- Windows WASAPI: https://learn.microsoft.com/en-us/windows/win32/coreaudio/wasapi
- Web Audio API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API
- Three.js: https://threejs.org/docs/
- LRCLIB: https://lrclib.net/
- React: https://react.dev/
- Rust: https://www.rust-lang.org/

---
