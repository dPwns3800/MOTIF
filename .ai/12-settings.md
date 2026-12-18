# 설정 명세

> 설정 카테고리와 구현 상태 표시 원칙을 정의한다.

**문서 버전:** 1.1  
**기준일:** 2026-12-18  
**상위 문서:** [AI.md](../AI.md)

---

## 8. 설정 구조

1. Appearance
2. Audio & Detection
3. Lyrics
4. Player & Island
5. Visualizer
6. Live Wallpaper
7. Displays
8. Performance
9. Library & History
10. Privacy & Permissions
11. Advanced

모든 설정은 실제 기능과 연결되어야 한다. 아직 구현되지 않은 기능은 Planned/Unavailable 상태로 표시하고, 동작하지 않는 가짜 토글을 제공하지 않는다.

---


## 설정 구현 원칙

- 모든 설정은 실제 기능과 연결되어야 한다.
- 아직 구현되지 않은 기능은 Planned/Unavailable로 표시한다.
- 동작하지 않는 가짜 토글을 제공하지 않는다.
- 설정 저장 실패와 초기화 동작을 사용자에게 알린다.
- 플랫폼에서 사용할 수 없는 옵션은 이유와 지원 범위를 설명한다.
