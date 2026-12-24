<img src="docs/readme/banner.png" width="100%" alt="java-texas-holdem — 베팅 없는 2인용 텍사스 홀덤 콘솔 게임. 취업 아카데미 Java 수업 과제, 1인, 2026.08.24 ~ 08.28, AI 활용 일지 포함. 7장에서 최강 5장을 5장 조합 21가지를 모두 판정해 고름, 족보 9종과 키커 비교, 클래스 8개 1,017줄(주석 · 빈 줄 포함, 표준 라이브러리만). 한 판의 진행(실행하면 입력 없이 끝까지): 카드 준비 — 52장을 만들고 섞음, 개인 카드 — 사용자 · 컴퓨터에게 2장씩, 공용 카드 — 플롭 3장 · 턴 1장 · 리버 1장 공개, 쇼다운 — 각자 7장에서 가장 강한 5장 판정, 승패 — 족보 → 비교값 순으로 비교해 출력">

<div align="center">

![Java](https://img.shields.io/badge/Java-표준_라이브러리만-007396?logo=openjdk&logoColor=white) ![Syntax](https://img.shields.io/badge/enum_·_Comparable_·_Collections-4A505A) ![AI log](https://img.shields.io/badge/AI_활용_일지-포함-555555)

**한국어** | [English](README.en.md)

</div>

> [!IMPORTANT]
> 취업 아카데미 Java 수업에서 과제로 낸 결과물입니다. 완성된 포커 게임이 아니라, 베팅 없이 한 판의 진행과 승패 판정만 하는 학습용 콘솔 프로그램입니다. 설계 초안과 문법 설명은 AI에게 받았고, AI가 한 일과 내가 한 일은 [아래](#ai와-나눈-일)에 나눠 적었습니다.

## 한눈에 보기

<table>
<tr><th width="110" align="left">기획 의도</th><td>수업에서 배운 클래스 · 캡슐화 · 컬렉션 · 예외 · enum · 인터페이스를 카드게임 하나에 직접 써 보자</td></tr>
<tr><th align="left">기간 · 수업</th><td>2026.08.24 ~ 08.28 · 1인 · 취업 아카데미 Java 수업 과제 (저장소에는 2026-09-22에 올림)</td></tr>
<tr><th align="left">기술</th><td>Java (표준 라이브러리만) · <code>List</code> / <code>ArrayList</code> · <code>Collections</code> · <code>enum</code> · <code>Comparable</code></td></tr>
<tr><th align="left">내 역할</th><td><b>AI 설명을 이해한 뒤 클래스 8개를 직접 입력 · 실행, AI 리뷰에서 나온 <code>Card</code> 설계 문제 수정, 같은 족보(패의 등급)끼리 승패를 가르는 비교 순서와 7장에서 5장을 고르는 21가지 조합의 흐름 확인</b> (설계 초안과 문법 설명은 AI에게 받음)</td></tr>
<tr><th align="left">주요 결과</th><td>각자 7장에서 <b>5장 조합 21가지</b>를 모두 판정해 가장 강한 5장을 고르고, <b>족보 9종</b>과 나머지 카드(키커)까지 비교해 승패를 가름<br>클래스 8개 · 1,017줄(주석 · 빈 줄 포함), 표준 라이브러리만 사용<br>AI에게 보낸 프롬프트와 고친 과정을 <a href="PROMPT_LOG.md">일지</a>와 <a href="CODE_REVIEW.md">리뷰 기록</a>으로 남김</td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-하나">무엇을 하나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-결과와-한계">결과와 한계</a> ·
<a href="#5-리뷰">리뷰</a> ·
<a href="#코드와-실행">코드와 실행</a>
</p>

## 1. 왜 만들었나

취업 아카데미 Java 수업 과제로, 수업에서 배운 클래스 · 캡슐화 · 컬렉션 · 예외 · `enum` · 인터페이스를 직접 써 보려고 만들었습니다. 텍사스 홀덤은 개인 카드 2장과 공용 카드 5장, 합쳐 7장에서 가장 강한 5장 조합(족보)을 만들어 겨루는 카드 게임입니다. 이 프로그램은 베팅 · 칩 · 블라인드(판마다 의무로 거는 돈) 없이 한 판의 진행과 승패 판정만 다룹니다. 이렇게 줄인 범위의 초안은 AI가 제안했습니다.

| 문제 | 해결 방향 |
|---|---|
| **52장을&nbsp;겹치지&nbsp;않게** | 수업 예제의 무작위 생성 · 중복 검사 방식 대신, 무늬 4개 × 숫자 13개를 이중 반복문으로 한 번씩 만든 뒤 섞음 |
| **7장&nbsp;중&nbsp;최강&nbsp;5장** | 5장을 고르는 대신 뺄 2장을 고르는 이중 반복문으로 21가지 조합을 모두 판정 |
| **같은&nbsp;족보의&nbsp;승패** | 족보 강도를 먼저 비교하고, 같으면 족보마다 정한 비교값(예: 원 페어는 페어 숫자 → 나머지 카드인 키커 높은 순)을 앞에서부터 비교 |

## 2. 무엇을 하나

실행하면 입력 없이 한 판이 끝까지 진행됩니다. 카드 52장을 섞어 사용자와 컴퓨터에게 2장씩 나눠 주고, 공용 카드 5장을 차례로 공개한 뒤 두 사람의 족보와 승자를 출력합니다.

```text
사용자 개인 카드: [[♠9], [◆Q]]
컴퓨터 개인 카드: [[♥J], [♣5]]
공용 카드: [[♥A], [♥10], [♠A], [◆K], [♠2]]

사용자 족보: 원 페어 / 비교값: [14, 13, 12, 10] / 최종 카드: [[♥A], [♠A], [◆K], [◆Q], [♥10]]
컴퓨터 족보: 원 페어 / 비교값: [14, 13, 11, 10] / 최종 카드: [[♥A], [♠A], [◆K], [♥J], [♥10]]

최종 결과: 사용자 승리!
덱에 남은 카드: 43
```

<p align="center"><sub>2026-12-24에 실행한 한 판의 출력 중 마지막 승부(쇼다운) 부분입니다. 카드를 섞기 때문에 실행할 때마다 달라집니다.</sub></p>

| 단계 | 하는 일 | 기술 |
|---|---|---|
| **카드&nbsp;준비** | 무늬 4개 × 숫자 13개로 52장을 만들고 섞음 | `List` · `ArrayList` · `Collections.shuffle()` |
| **배분&nbsp;·&nbsp;공개** | 개인 카드를 2장씩 나눠 주고, 공용 카드 5장을 세 번에 나눠(플롭 3장 · 턴 1장 · 리버 1장) 공개 | 3장째를 받으면 `IllegalStateException` · 읽기 전용 리스트 |
| **족보&nbsp;판정** | 각자 7장에서 가장 강한 5장과 족보를 찾음 | `enum`(족보 9종) · 이중 반복문 |
| **승패** | 두 결과를 비교해 승 · 패 · 무승부를 출력 | `Comparable`의 `compareTo()` |

## 3. 어떻게 만들었나

진행 · 판정 · 결과 비교를 서로 다른 클래스가 맡습니다. `TexasHoldemGame`은 족보를 계산하지 않고 7장을 `HandEvaluator`에 넘긴 뒤, 돌아온 `HandResult` 둘을 비교한 값을 승 · 패 · 무승부로 바꿔 출력합니다.

```mermaid
flowchart LR
    A[52장 만들기 · 섞기<br/>Card · Deck] --> B[개인 카드 2장씩<br/>Player]
    B --> C[공용 카드 5장 공개<br/>플롭 · 턴 · 리버]
    C --> D[7장 묶기<br/>개인 2 + 공용 5]
    D --> E[5장 조합 21가지 판정<br/>HandEvaluator · HandRank]
    E --> F[족보 → 비교값 비교<br/>HandResult.compareTo]
    F --> G[승 · 패 · 무승부 출력<br/>TexasHoldemGame]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class A,E,F mine
    class B,C,D,G plain
```

<p align="center"><sub>빨간 굵은 테두리 = 직접 고치거나 실행 순서를 따라가며 확인했다고 기록한 부분 · 회색 = AI 설명을 듣고 입력한 나머지 단계</sub></p>

### AI와 나눈 일

| | 맡은 일 |
|---|---|
| **AI&nbsp;코딩&nbsp;도구** | 설명한 게임이 텍사스 홀덤임을 확인, 간소화 범위와 클래스 다이어그램 초안, 구현 순서와 메서드 책임 설명, 처음 본 문법(`Collections.shuffle` · `unmodifiableList` · `IllegalStateException` · `enum` · `Comparable`)의 예제와 주석, 작성한 파일 검토와 컴파일 확인, Main의 5장 테스트를 7장 테스트로 바꾼 수정 1건 |
| **나** | AI 설명을 이해한 뒤 패키지와 클래스 8개를 직접 입력 · 실행, AI 리뷰에서 나온 `Card` 설계 문제 수정, 수업 코드와 비교해 52장 생성 방식 결정, 족보별 비교값 순서와 21가지 조합 · `compareTo()` 흐름 확인, AI 초안의 `equals` · `hashCode` · `reset`은 만들지 않고 다이어그램을 코드에 맞게 고침 |

<p align="center"><sub>전체 코드를 한 번에 만들어 달라고 하지 않았고, 첫 프롬프트에 "절대 너가 만들지 말고 지금은 설계를 하려고 한다"고 적었습니다. 프롬프트 전문은 <a href="PROMPT_LOG.md">일지</a>에 있습니다.</sub></p>

<table>
<tr><th width="70" align="left">상황</th><td>처음에는 <code>Card</code> 클래스에 무늬 4개 배열과 숫자 13개 배열을 필드로 넣었습니다. 카드 한 장이 아니라 카드 전체 후보를 들고 있는 모양이었습니다.</td></tr>
<tr><th align="left">한 일</th><td>AI에게 리뷰를 요청해 객체 하나는 특정 카드 한 장만 표현해야 한다는 설명을 듣고, <code>Card</code>가 <code>final</code> 무늬 · 숫자 한 쌍만 갖도록 직접 고쳤습니다. 52장을 만드는 일은 <code>Deck</code>으로 옮겼습니다.</td></tr>
<tr><th align="left">결과</th><td><code>Deck</code>이 이중 반복문으로 <b>52장을 한 번씩</b> 만들고 섞습니다. 한 판에 9장을 쓰고 나면 출력 마지막 줄에 "덱에 남은 카드: 43"이 찍힙니다.</td></tr>
</table>

## 4. 결과와 한계

<img src="docs/readme/judge.png" width="100%" alt="2026-12-24에 실제로 실행한 한 판. 사용자는 개인 카드 스페이드 9, 다이아몬드 Q와 공용 카드 하트 A, 하트 10, 스페이드 A, 다이아몬드 K, 스페이드 2를 받아, 가장 강한 5장이 하트 A, 스페이드 A, 다이아몬드 K, 다이아몬드 Q, 하트 10인 원 페어이고 비교값은 14, 13, 12, 10. 컴퓨터는 개인 카드 하트 J, 클럽 5를 받아, 가장 강한 5장이 하트 A, 스페이드 A, 다이아몬드 K, 하트 J, 하트 10인 원 페어이고 비교값은 14, 13, 11, 10. 세 번째 비교값 12가 11보다 커서 사용자 승리. 7장에서 2장을 빼는 방법 21가지를 모두 판정하며, 원 페어의 비교값은 페어 숫자와 남은 3장을 높은 순으로 둔 것">

<p align="center"><sub>위 2절의 출력과 같은 판입니다. 둘 다 A 원 페어라 족보로는 갈리지 않고, 비교값 세 번째(Q 대 J)에서 승패가 정해졌습니다.</sub></p>

| 항목 | 결과 |
|---|---|
| 족보&nbsp;판정 | 하이 카드부터 스트레이트 플러시까지 **9종**, A-2-3-4-5 스트레이트 포함 |
| 최강&nbsp;5장 | 7장에서 뺄 2장을 고르는 이중 반복문으로 5장 조합 **21가지**를 모두 판정 |
| 동점&nbsp;처리 | 족보가 같으면 비교값을 앞에서부터 비교하고, 끝까지 같으면 무승부 |
| 규모 | 클래스 8개(enum 1개 포함) · 1,017줄(주석만 있는 줄 341 · 빈 줄 202 포함) · 외부 라이브러리 없음. AI가 준 예제 · 주석이 어느 줄인지는 기록에 없음 |
| 실행&nbsp;확인 | 아래 명령 두 줄로 컴파일 · 실행됨 (JDK 22.0.2, 2026-12-24) |

> [!WARNING]
> **한계** — 베팅 · 칩 · 블라인드와 여러 판 진행, 3인 이상은 없습니다. 실행하면 입력 없이 끝까지 진행되어 사용자도 컴퓨터도 선택을 하지 않습니다. 단위 테스트가 없어 족보 판정은 콘솔 실행으로만 확인했습니다. 과제 기간(8월 24 ~ 28일)이 지난 2026-09-22에 한 번에 올려 코드 커밋이 1개뿐이라, 고친 과정은 커밋이 아니라 문서 기록으로만 남아 있습니다.

## 5. 리뷰

판정(`HandEvaluator`) · 결과 비교(`HandResult`) · 진행(`TexasHoldemGame`)으로 책임을 나눠 보며 **한 클래스가 모든 일을 하면 왜 곤란한지**를 이해했습니다. AI가 초안을 그려 준 클래스 다이어그램도 고정된 정답이 아니라, 이번 범위에서 쓰지 않는 메서드를 빼며 구현에 맞춰 고쳐 가는 문서라는 것을 경험했습니다.

**다시 한다면** 족보 9종과 동점 비교를 단위 테스트로 먼저 적어 두고, 콘솔 출력을 눈으로 보는 대신 테스트로 판정을 확인하겠습니다.

## 코드와 실행

| 위치 | 내용 |
|---|---|
| [`HandEvaluator.java`](src/hk/texasholdem/HandEvaluator.java) | 5장 족보 판정, 7장에서 가장 강한 5장 고르기 |
| [`HandResult.java`](src/hk/texasholdem/HandResult.java) · [`HandRank.java`](src/hk/texasholdem/HandRank.java) | 판정 결과와 비교(`compareTo`) · 족보 9종(enum) |
| [`Card.java`](src/hk/texasholdem/Card.java) · [`Deck.java`](src/hk/texasholdem/Deck.java) · [`Player.java`](src/hk/texasholdem/Player.java) | 카드 한 장 · 52장 만들기와 섞기 · 개인 카드 2장 |
| [`TexasHoldemGame.java`](src/hk/texasholdem/TexasHoldemGame.java) · [`TexasHoldemMain.java`](src/hk/texasholdem/TexasHoldemMain.java) | 한 판 진행과 승자 출력 · 실행 진입점 |

```bash
javac -encoding UTF-8 -d out src/hk/texasholdem/*.java
java -Dstdout.encoding=UTF-8 -cp out hk.texasholdem.TexasHoldemMain
```

외부 라이브러리 없이 JDK만 있으면 됩니다. JDK 21에서 개발했다고 기록되어 있고, 2026-12-24에 JDK 22.0.2로 다시 확인했습니다(다른 버전에서는 실행해 보지 않음). 두 옵션은 Windows 콘솔에서 카드 문양과 한글이 깨지지 않게 하려는 것입니다.

## 더 보기

| 문서 | 내용 |
|---|---|
| [프로젝트&nbsp;기록&nbsp;전체](docs/프로젝트_기록.md) | 이전 README 전체 (한 판 전체 출력 · 주요 클래스 · 만든 과정 · 수업 코드 활용 · 기여도와 핵심 코드 설명) |
| [AI&nbsp;프롬프트&nbsp;일지](PROMPT_LOG.md) | AI에게 보낸 프롬프트 4건의 전문과 답변 요약, 다시 물은 사례 2건 |
| [코드&nbsp;리뷰&nbsp;·&nbsp;디버깅&nbsp;일지](CODE_REVIEW.md) | AI 초안에서 뺀 것, 고치기 전 · 후 코드, 클래스별 구조 설명 |
| [클래스&nbsp;다이어그램](docs/class-diagram.png) | 클래스 8개의 필드 · 메서드 · 관계 |

<sub>수업 자료와 강사 코드는 넣지 않았습니다 · 외부 라이브러리와 데이터 없음 · 라이선스 파일 없음</sub>
