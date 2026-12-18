# 플랫폼 지원 범위와 제약

> Windows, macOS, iPhone/Safari의 공개 API 및 권한 한계를 명시한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 7. 플랫폼 전략과 제약

### Windows 11 — 첫 번째 데스크톱 타깃
조사 및 구현 우선순위:
- GSMTC: 호환 미디어 세션의 메타데이터와 지원되는 컨트롤
- WASAPI Loopback: 시스템 오디오 신호 캡처
- Tauri 2 + Rust: 데스크톱 셸과 네이티브 브리지
- Win32/Windows API: 투명 창, Always-on-top, 모니터, DPI, 전체 화면 처리
- GPU 렌더링: 실시간 배경화면 엔진

GSMTC는 원시 PCM 오디오 캡처 API가 아니다. WASAPI Loopback은 별도 오디오 신호 경로다.

### macOS
- 별도 네이티브 어댑터로 설계
- 공개 API와 앱별 지원 여부를 확인
- Music/Spotify 등의 앱 제어 및 메타데이터 접근은 앱별 권한과 API 지원성 검증
- 시스템 오디오 캡처는 OS 버전, 권한, API 제약을 확인한 후 구현
- 비공개 API 의존을 기본 설계로 삼지 않음

### iPhone / Safari / PWA
- Safari/PWA가 다른 앱의 Now Playing 메타데이터나 시스템 오디오를 자유롭게 읽을 수 있다고 가정하지 않음
- 네이티브 앱도 공개 API 및 entitlement 범위 내에서만 기능 제공
- 지원되지 않는 경우 Demo/Preview로 명확히 표시
- 데모 데이터를 실제 감지처럼 표현하지 않음

---
