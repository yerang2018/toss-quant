# HANDOFF

## 현재 상태
- main: 1~3단계 완료(API 클라이언트, 보유종목 CLI, 조회 전용 MCP 서버).
- Agensi 스킬 마켓플레이스에 무료 스킬로 공개됨: https://www.agensi.io/skills/toss-securities-holdings-p-l-viewer-read-only
- 미병합 브랜치: `claude/elegant-sagan-w0jor3`(백테스트, 원화 합계), `claude/toss-securities-api-portfolio-j2ty89`(고정 IP 서버 경유).

## 한 일
- README 맨 위에 영어 소개, Agensi 링크, 스크린샷(docs/images, 예시 데이터) 추가. 한국어 내용은 아래에 그대로 유지.

## 남은 일
- 미병합 브랜치 검토 후 main에 합치기, 4~5단계(백테스트·전략) 마무리.
- Agensi 패키지는 영어로 번역한 별도 사본(저장소 코드는 한국어 그대로). 코드를 바꾸면 Agensi ZIP도 다시 올려야 함(재승인 필요).

## 주의할 점
- docs/images 스크린샷은 실제 계좌가 아닌 예시 데이터.
- .env, 토큰 캐시는 절대 커밋 금지.
