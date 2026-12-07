# story-stock-v2

[story-stock](https://github.com/dearyour/story-stock)의 두 번째 판이에요. 주식 분석 보고서나 어려운 기술 개념을
**한국어 쉬운 말 스크롤 스토리**(단일 HTML)로 만들어요.

v1은 그림이 위, 글이 아래 띠에 있어요. 소리로 들을 때는 괜찮지만 읽을 때는 눈이 위아래로 오가요.
v2는 글이 **그 박자에 볼 그림 바로 옆**에 붙어요.

- 글을 읽는 동안 그림은 멈추고, 볼 자리 둘레만 밝아요.
- 스크롤하면 글이 흐려지고 그림이 움직여요. 움직임은 다음 글이 뜰 자리에서 끝나요.
- 글 자리는 엔진이 골라요. 박자의 처음 · 가운데 · 끝 그림을 겹쳐 보고 그림이 가장 적게 지나가는 곳에 앉혀요.
- 검사 도구가 글과 볼 자리 사이 거리, 글 밑을 지나는 그림의 양을 재서 경고해요.

자세한 문법은 [skills/story-stock-v2/references/gaze.md](skills/story-stock-v2/references/gaze.md)에 있어요.

## 설치

```bash
curl -fsSL https://raw.githubusercontent.com/dearyour/story-stock-v2/main/install.sh | bash
```

또는 Claude Code에서:

```text
/plugin marketplace add dearyour/story-stock-v2
/plugin install story-stock-v2@story-stock-v2
```

> 예시 보고서(SNDK, 기준일 2026-10-26)는 공개 시장 데이터를 AI가 분석한 것이며 투자 권유가 아니에요.

## 라이선스

MIT
