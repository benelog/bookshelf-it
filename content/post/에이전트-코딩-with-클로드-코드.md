---
date: 2026-11-22
title: 에이전트 코딩 with 클로드 코드
tags: [ai, 생산성, software-engineering]
---

![](https://image.yes24.com/goods/195414502/XL)

https://www.yes24.com/product/goods/195414502

## 감상
### 2026-11-22
다른 분이 클로드 코드를 어떻게 쓰는지 구체적으로 들여다 보고 중간중간 유용한 팁을 발견할 수 있어서 도움이 되었다.

## 인상 깊은 단락

### p105
Ctrl + G 단축키

### p129
CLAUDE.md에 규칙은 구체적으로

> "깔끔한 코드를 작성해줘"보다 함수는 20줄 이하로 작성해줘"가 Claude에게 더 명확합니다.

### p206
macOS의 CLI에서는 이미지 붙여넣기가 동작하지 않음. Linux에서는 잘 되길래 다른 OS도 다 될 줄 알았는데 의외다.

### p518

https://www.anthropic.com/research/building-c-compiler 사례의 교훈

1. 테스트 품질이 가장 중요
2. 작업을 잘게 나눠야 병렬화가 됨
3. 에이전트 진행 상황을 꾸준히 봐야 낭비를 줄임

### p536
https://containers.dev/ 소개

### p529
`/sandbox` : https://code.claude.com/docs/en/sandboxing

### p549
JWT의 특징

* 서버가 토큰을 발급하고 클라이언트가 토큰을 저장. 서버는 토큰의 유효성만 검증, 세션 상태를 저장하지 않음.
* 확장성이 장점. 서버가 상태를 저장하지 않으므로 수평확장이 쉬움.
