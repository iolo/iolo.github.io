---
title: AI시대의 개발자 삼부작을 마무리하며...
layout: post
date: 2026-12-01
tags: [ai, presentation]
---

<figure>
  <img src="/files/hichhikers-whale.webp">
  <figcaption>Hello, Ground! I wonder if it'll be friends with me?</figcaption>
</figure>

지난 3년 동안 매년 한 번씩 'AI 시대의 개발자'를 주제로 발표했다.

처음부터 시리즈로 기획한 것은 아니었다. AI 기술이 워낙 빠르게 변화하다 보니 매년 새로운 이야깃거리가 생겼고, 이전 발표에서 다뤘던 문제들이 어떻게 달라졌는지 궁금하기도 했다.

그렇게 세 번의 발표를 하고 나니 나름의 연대기가 되었다.

## 2024 — AI 시대를 준비하는 개발자를 위한 안내서

부제: AI 시대에는 개발자가 필요 없다며?

[발표자료 보기](https://docs.google.com/presentation/d/1OiUm4Ew3jqEyr3WYLRzjw3NIfe9DyWuTDND4Fuq1bt8/edit)
<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vT-LO_yzx7ufL8GGr75wQH8iU39QvufQb_WUenVfJrzIW1JKPlaB3Q3SB1yDEerYS_0uDYWDC_Yl2ac/pubembed?start=false&loop=false&delayms=3000" frameborder="0" width="960" height="569" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>


ChatGPT와 GitHub Copilot을 비롯한 생성형 AI가 개발자들의 관심을 끌던 시기.

AI, 머신러닝, 딥러닝, LLM의 관계부터 LLM의 동작 원리와 한계, 프롬프트 엔지니어링, AI를 개발 도구로 활용하는 방법 등을 살펴봤다.

당시의 관심사는 비교적 단순했다.

**AI가 무엇을 할 수 있고, 개발자는 이를 어떻게 활용할 것인가?**

AI as a Tool. AI를 코딩 보조 도구 또는 페어 프로그래밍 파트너로 활용하자는 이야기였다.

물론 그때도 AI가 개발자를 대체할 것이라는 이야기는 있었다. 하지만 정작 AI가 무엇을 잘하고 무엇을 못하는지, 왜 그런지부터 알아야 하지 않을까?

知彼知己 百戰不殆.

AI가 잘하는 일, 못하는 일, 그리고 하면 안 되는 일을 구분하고, 기존 개발 역량에 AI 활용 능력을 더하자는 것이 주된 메시지였다.

## 2025 — AI 시대를 살아가는 개발자를 위한 안내서

부제: 바이브 코딩의 빛과 그림자

[발표자료 보기](https://docs.google.com/presentation/d/1oiKIz99yLrOvf6naYuJqfRoGhCWRJcDVcR26_hETjio/edit)
<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vSKw1K2lojXtDUpHsNIosFKaSW36VYUSBuKihhApMQol9okTqWGm3oGpRg5VDUnl5LiRlX5CdX0oDiv/pubembed?start=false&loop=false&delayms=3000" frameborder="0" width="960" height="569" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

바이브 코딩이 화제가 되었다.

"말만 하면 프로그램을 만들어 준다!"

과장된 기대와 화려한 데모가 넘쳐났지만, 실제 프로젝트에 적용해 보면 생각만큼 간단하지 않았다.

코드를 작성하는 능력만으로 소프트웨어 개발이 완성되는 것은 아니니까.

이 무렵 Claude Code를 비롯한 코딩 에이전트들이 등장하면서 AI는 코드를 제안하는 수준을 넘어 파일을 수정하고, 명령을 실행하고, 테스트하는 등 실제 개발 작업을 수행하기 시작했다.

하지만 프로젝트가 커지고 작업이 길어지면 새로운 문제들이 나타났다.

컨텍스트 윈도우의 한계, 프로젝트 전체에 대한 이해 부족, 세션 간 상태 관리, 일관성, 검증, 그리고 토큰 비용.

이를 해결하기 위해 AGENTS.md, MCP, RAG, SDD, 에이전틱 디자인 패턴 등을 살펴봤다.

당시에는 각각의 기술과 문제를 여러 장에 걸쳐 설명했지만, 지금 돌아보면 상당 부분은 **컨텍스트 엔지니어링(Context Engineering)**이라는 개념으로 정리할 수 있다.

필요한 정보를, 필요한 시점에, 적절한 분량으로 제공하고 유지하는 것.

AI에게 무엇을 시킬 것인가뿐 아니라, **AI가 무엇을 알고 있어야 하는가**가 중요해진 것이다.

## 2026 — AI 시대를 방황하는 개발자를 위한 안내서

부제: 플레이어에서 감독으로?

[발표자료 보기](https://docs.google.com/presentation/d/1Mpjd4cK5ovyhQ2Jf871JJTty8-izUpeyYPNPF4kLM70/edit)
<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vQ_WZvV6yi52XhbHbNsae3nw9ebUJT2Wx-AfklsQBdDQcRkx--hy_T__w_MuNJ0OY6Ljl2Zg_lmEYHC/pubembed?start=false&loop=false&delayms=3000" frameborder="0" width="960" height="569" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

올해의 주제는 랄프 루프(Ralph Loop)와 하네스 엔지니어링(Harness Engineering).

랄프 루프의 아이디어는 놀랄 만큼 단순하다.

에이전트를 `while` 루프 안에 넣고 계속 실행한다.

이렇게 간단한 아이디어가 장시간 작업을 지속하는 방법으로 주목받았다. 하지만 지속적인 실행이 지속적인 개선을 보장하지는 않는다. 잘못하면 지속적인 토큰 낭비가 될 뿐이다.

여기서 하네스 엔지니어링이 중요해진다.

하네스는 실행 환경, 컨텍스트, 상태 관리, 도구, 테스트, 검증, 피드백 등을 하나의 체계로 구성하여 에이전트의 작업이 원하는 결과로 수렴하도록 돕는다.

중요한 것은 루프를 얼마나 오래 실행하는가가 아니라 **얼마나 빠르고 안정적으로 원하는 결과에 도달하는가**이다.

돌아보면 자동완성에서 프롬프트 엔지니어링, 컨텍스트 엔지니어링, 에이전트와 루프, 하네스 엔지니어링까지의 변화는 흥미롭다.

이전 기술이 사라지고 새로운 기술로 대체되는 것이 아니다. 기존의 기술과 아이디어가 새로운 구조 속에서 결합하면서 점점 더 큰 단위의 작업을 AI에게 위임할 수 있게 되었다.

그리고 재미있게도 그 과정에서 다시 만나게 되는 것은 상태 관리, 반복, 피드백, 오류 복구, 검증, 자원 관리 같은 오래된 소프트웨어 엔지니어링의 문제들이다.

이제 개발자 한 사람이 AI를 이용해 수행할 수 있는 작업의 범위는 이전보다 훨씬 넓어졌다.

그렇다면 개발자의 역할도 달라져야 할까?

플레이어, 플레잉코치, 코치, 감독.

같은 AI를 활용하더라도 각자의 역할에 따라 추구하는 목표와 성공의 기준은 다르다.

직접 코드를 작성할 수도 있고, AI가 작성한 코드를 통제하고 유지보수할 수도 있고, 개발 과정을 설계하거나 제품 전체의 결과를 책임질 수도 있다.

**AI를 잘 활용한다는 것은 무조건 많은 일을 AI에게 맡기는 것이 아니라, 자신이 추구하는 목표에 맞게 활용하는 것이다.**

그렇다고 모든 개발자가 감독이 되어야 할까?

글쎄.

## 그리고…

세 번의 발표를 한 줄씩 정리하면 이렇다.

- **2024 — 준비:** AI는 무엇이고, 어떻게 활용할 것인가?
- **2025 — 협업:** AI와 함께 어떻게 소프트웨어를 개발할 것인가?
- **2026 — 선택:** AI가 더 많은 일을 할 수 있게 된 지금, 나는 무엇을 할 것인가?

3년 사이에 AI는 놀랄 만큼 발전했다. 그 변화를 따라잡는 것만으로도 벅찰 때가 많았다.

흥미로운 것은 AI가 발전할수록 개발자가 할 수 있는 일이 줄어드는 것만은 아니라는 점이다. 오히려 이전에는 엄두를 내지 못했던 일들을 시도할 기회도 생겼다.

물론 그 기회를 어떻게 활용할지는 또 다른 문제다.

세 번의 발표를 준비하면서 내 생각도 조금씩 달라졌다. 아직 무엇이 정답인지는 모르겠다. 어쩌면 애초에 모두에게 적용되는 정답 같은 건 없을지도 모르고.

아무튼 이 시리즈는 여기서 마무리하려 한다.

<figure>
  <img src="/files/hichhikers-dolphin.webp">
  <figcaption>So long, and thanks for all the programmers! 🐬</figcaption>
</figure>

