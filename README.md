# ground-stone-skills

[Claude Code](https://docs.claude.com/en/docs/claude-code) (그리고 `SKILL.md`를
읽는 모든 에이전트 런타임)용 스킬 모음입니다.

## 수록 스킬

| 스킬 | 설명 |
|------|------|
| [**ground-stone** (간석기)](ground-stone/) | 디버거가 무용지물이거나 오히려 해로운 상황 — 하이젠버그, 실시간 오디오/비디오 콜백, 시스템 서비스 내부 코드, 멀티프로세스/멀티스레드, 릴리스·CI 전용 장애 — 에서 print/로그/트레이스 수사를 규율 있게 수행하는 법을 가르칩니다. |

자세한 내용은 각 스킬 폴더의 README를 보세요:
[한국어](ground-stone/README.ko.md) · [English](ground-stone/README.md)

## 설치

원하는 스킬 폴더를 스킬 디렉터리에 복사하면 끝입니다.

```bash
# 프로젝트 단위
cp -r ground-stone <저장소>/.claude/skills/

# 또는 사용자 단위
cp -r ground-stone ~/.claude/skills/
```

## 라이선스

[MIT](ground-stone/LICENSE)
