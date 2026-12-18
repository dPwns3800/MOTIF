# 시각화 및 Live Wallpaper 엔진

> 시각화 유형, GPU 씬, 반응 설정과 성능 원칙을 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## Audio Visualizer 기능

- Spectrum
- Waveform
- Bass / Mid / Treble
- RMS / Peak
- Beat Detection
- Beat Glow
- Edge Lighting
- 앨범 아트 기반 Ambient Glow
- 민감도, 스무딩, 반응 속도 조절
- 오디오가 없을 때의 Idle Ambient 모드

## Live Wallpaper Studio

- Three.js/WebGL 등 검증된 GPU 렌더링 기술을 활용한 3D 씬
- 씬 라이브러리와 미리보기
- 주파수별 오브젝트 반응 설정
- 씬 즐겨찾기 및 자동 전환
- 움직임·강도·감도 설정
- Energy Saver
- 지원 플랫폼에서 배경화면 적용 및 녹화/내보내기

## 렌더링 원칙

- Audio Signal Channel의 데이터만 오디오 반응형 효과의 입력으로 사용한다.
- 메타데이터만 제공되는 상태에서 실제 오디오 분석을 수행하는 것처럼 표시하지 않는다.
- 유휴 상태에서는 불필요한 렌더 루프를 중지하거나 낮은 빈도로 전환한다.
- 씬 전환 시 GPU 리소스, 타이머, 이벤트 리스너를 정리한다.
- 프레임률·품질·전력 소비 간 선택이 가능하도록 성능 프리셋을 둔다.
- Reduce Motion 및 Energy Saver 설정을 존중한다.

## 플랫폼 경계

배경화면 적용은 OS별 구현 방식과 권한에 종속된다. 웹 미리보기만 가능한 환경에서는 Preview로 명시하고, 실제 데스크톱 배경화면으로 적용된다고 주장하지 않는다.
