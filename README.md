# Balloon Game

어린이 풍선 게임 웹앱.

## 구성

- `index.html`
- `balloon-pop-mobile (2).html`

저장소를 내려받아 `index.html`을 브라우저에서 열어 화면을 확인할 수 있습니다. 외부 라이브러리나 API가 필요한 기능은 별도 설정이 필요할 수 있습니다.

> 소스 구성 확인 기준이며, 전체 기능·보안·배포 상태는 별도로 검증해야 합니다.

---
[좋은기분 프로젝트 라이브러리](https://github.com/philgoose)

## 2026-12-28 · 사용자 중심 개선

풍선 터뜨리기 게임의 터치·입력 흐름을 연습합니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 가상 활동 시작
2. 화면 조작
3. 쉬는 시간
4. 점수 기록 확인

### 검수할 항목
- [ ] 터치
- [ ] 화면 회전
- [ ] 시작/종료
- [ ] 소리 설정이 있는 경우 조절

### 사용 범위
화면 이용 시간과 주변 환경을 보호자가 확인하세요.

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

