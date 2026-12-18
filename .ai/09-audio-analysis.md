# Audio Signal Analysis

> 시스템 오디오 신호 획득과 분석을 Now Playing 메타데이터와 분리해 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 오디오 신호 채널

- PCM samples where permitted
- FFT
- Bass / Mid / Treble
- RMS / Peak
- Beat-related features

## 핵심 원칙

메타데이터 감지와 원시 오디오 분석은 별도 채널이며 서로 다른 권한과 플랫폼 API를 사용한다. 메타데이터를 읽을 수 있다는 사실이 원시 오디오를 읽을 수 있다는 뜻은 아니다.

## 모듈

- AudioSignalManager
- 분석 수학 및 필터링 코어
- VisualizerEngine에 전달하는 표준 분석 프레임
- 민감도·스무딩·반응 속도 설정

## 기존 코드 재사용 후보

실제 저장소에서 파일 존재와 구현 상태를 확인한 뒤 재사용한다.
- `src/motif/core/analysisMath.ts`
- `src/motif/platform/web/analysis.ts`
- `AudioAnalysisAdapter`

## 검증

- 입력이 없을 때 0 또는 Idle 상태를 안정적으로 처리
- 음량이 낮거나 노이즈가 있는 입력에서 과도한 반응 억제
- 분석 프레임 누락·지연 처리
- 장시간 실행 후 메모리·CPU/GPU 사용량 확인
- 캡처 권한 거부 및 장치 변경 처리
