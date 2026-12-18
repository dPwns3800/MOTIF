# 개발 로드맵

> 단계별 구현 순서와 각 단계의 범위를 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 9. 개발 로드맵

### Phase 0 — 저장소 감사 및 기준선
- 현재 저장소 구조와 실행 방법 확인
- 기존 기능과 테스트 결과 확인
- 기존 코드 재사용 가능성 평가
- 기준 커밋 생성
- 위험 요소와 미확인 사항 기록

### Phase 1 — Unified Experience / Floating Island
- MOTIF 디자인 시스템
- Now Playing 중심 메인 화면
- Demo / Developer Test Mode 분리
- Floating Island Idle, Compact, Expanded
- 독립 상태 모델
- Hover, Click, Lock, Outside Click
- 앨범 아트 및 색상 기반 Glow
- 반응형 웹 프로토타입

### Phase 2 — Visualizer & Ambient Engine
- 기존 분석 엔진 재사용
- Beat Detection
- Beat Glow / Edge Lighting
- 감도 및 스무딩 설정
- Idle Ambient
- 성능 프로파일링

### Phase 3 — Lyrics Studio
- 가사 소스 연동 검증
- 타임드 가사 파싱
- 줄 단위 싱크
- 단어 단위 싱크(데이터가 있는 경우)
- 가사 표현 모드
- 검색 실패 및 미지원 상태 처리

### Phase 4 — Live Wallpaper Studio
- GPU 씬 엔진
- 씬 라이브러리
- 오디오 대역별 반응
- 씬 프리뷰와 설정
- 품질/성능 프리셋
- 절전 모드

### Phase 5 — Settings & Library
- 11개 설정 섹션
- 설정 영구 저장
- 최근 재생 및 즐겨찾기
- 감상 기록
- 로컬 데이터 관리 및 초기화

### Phase 6 — Windows Native Integration
- Tauri 2 + Rust
- GSMTC
- WASAPI Loopback
- 네이티브 투명 오버레이
- 트레이 및 글로벌 단축키
- 전체 화면 감지
- 멀티 모니터 및 DPI

### Phase 7 — 추가 플랫폼 및 고도화
- macOS 지원성 검증 및 별도 어댑터
- iOS 공개 API 범위 내 기능 검토
- 안정성, 접근성, 성능, 설치/업데이트 체계

---
