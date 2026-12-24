<img src="docs/readme/banner_en.png" width="100%" alt="java-texas-holdem — two-player Texas Hold'em console game, no betting. Job-training academy Java assignment, solo, Aug 24 – 28, 2026, AI usage log included. 7 cards to best 5 with all 21 combinations judged, 9 ranks plus kickers, 8 classes and 1,017 lines (comments and blank lines included, standard library only). One hand (runs to the end with no input): Deck — build 52 cards and shuffle, Hole cards — 2 each to user and computer, Community — flop 3 · turn 1 · river 1, Showdown — best 5 of each player's 7 cards, Winner — compare rank, then tie-break values">

<div align="center">

![Java](https://img.shields.io/badge/Java-standard_library_only-007396?logo=openjdk&logoColor=white) ![Syntax](https://img.shields.io/badge/enum_·_Comparable_·_Collections-4A505A) ![AI log](https://img.shields.io/badge/AI_usage_log-included-555555)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> This is an assignment I submitted in a Java class at a job-training academy. It is not a finished poker game but a console program for learning that plays one hand without betting and decides the winner. The design draft and syntax explanations came from AI; what AI did and what I did are listed [below](#work-split-with-ai).

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>Use the classes, encapsulation, collections, exceptions, enum and interfaces from class in one card game of my own</td></tr>
<tr><th align="left">Period · Class</th><td>Aug 24 – 28, 2026 · solo · Java class assignment at a job-training academy (pushed to this repository on 2026-09-22)</td></tr>
<tr><th align="left">Stack</th><td>Java (standard library only) · <code>List</code> / <code>ArrayList</code> · <code>Collections</code> · <code>enum</code> · <code>Comparable</code></td></tr>
<tr><th align="left">My role</th><td><b>Typed and ran the 8 classes after understanding AI's explanations, fixed the <code>Card</code> design problem raised in an AI review, checked the order of the values that break a tie between hands of the same rank and the flow of the 21 ways to pick 5 of 7 cards</b> (design draft and syntax explanations came from AI)</td></tr>
<tr><th align="left">Key results</th><td>Judges <b>all 21 five-card combinations</b> of each player's 7 cards to pick the strongest 5, and settles the winner by <b>9 hand ranks</b> and the leftover cards (kickers)<br>8 classes · 1,017 lines (comments and blank lines included), standard library only<br>The prompts sent to AI and the fixes are kept in a <a href="PROMPT_LOG.md">prompt log</a> and a <a href="CODE_REVIEW.md">review log</a></td></tr>
</table>

<p align="center">
<a href="#1-why-i-built-it">Why I built it</a> ·
<a href="#2-what-it-does">What it does</a> ·
<a href="#3-how-i-built-it">How I built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#code-and-running-it">Code and running it</a>
</p>

## 1. Why I built it

I built this for a Java class assignment at a job-training academy, to try out what the class had covered (classes, encapsulation, collections, exceptions, `enum`, interfaces). Texas Hold'em is a card game where each player makes the strongest 5-card hand out of 7 cards: 2 hole cards of their own and 5 shared community cards. This program covers one hand and deciding the winner, without betting, chips or blinds (forced bets posted each hand). AI proposed the draft of this reduced scope.

| Problem | Approach |
|---|---|
| **52&nbsp;cards,&nbsp;no&nbsp;duplicates** | Instead of the class example's random generation with duplicate checks, build each of 4 suits × 13 ranks once in a nested loop, then shuffle |
| **Best&nbsp;5&nbsp;of&nbsp;7** | Instead of choosing 5 cards, choose the 2 to drop in a nested loop and judge all 21 combinations |
| **Same&nbsp;hand&nbsp;rank** | Compare rank strength first; if equal, compare the tie-break values defined for each rank from the front (for one pair: the pair rank, then the leftover cards, called kickers, from high to low) |

## 2. What it does

Run it and one hand plays to the end with no input. It shuffles 52 cards, deals 2 each to the user and the computer, reveals the 5 community cards in turn, then prints both hands and the winner.

```text
사용자 개인 카드: [[♠9], [◆Q]]
컴퓨터 개인 카드: [[♥J], [♣5]]
공용 카드: [[♥A], [♥10], [♠A], [◆K], [♠2]]

사용자 족보: 원 페어 / 비교값: [14, 13, 12, 10] / 최종 카드: [[♥A], [♠A], [◆K], [◆Q], [♥10]]
컴퓨터 족보: 원 페어 / 비교값: [14, 13, 11, 10] / 최종 카드: [[♥A], [♠A], [◆K], [♥J], [♥10]]

최종 결과: 사용자 승리!
덱에 남은 카드: 43
```

<p align="center"><sub>The final showdown of one hand run on 2026-12-24. The program prints in Korean: user and computer hole cards, community cards, each hand as rank / tie-break values / final five, the result (user wins) and the cards left in the deck. Cards are shuffled, so every run differs.</sub></p>

| Step | What happens | Tech |
|---|---|---|
| **Deck** | Builds 52 cards from 4 suits × 13 ranks and shuffles | `List` · `ArrayList` · `Collections.shuffle()` |
| **Deal&nbsp;·&nbsp;reveal** | Deals 2 hole cards each, then reveals the 5 community cards in three rounds (flop 3 · turn 1 · river 1) | `IllegalStateException` on a third hole card · read-only list |
| **Hand&nbsp;ranking** | Finds the strongest 5 of each player's 7 cards and its rank | `enum` (9 hand ranks) · nested loop |
| **Winner** | Compares the two results and prints win · loss · tie | `compareTo()` of `Comparable` |

## 3. How I built it

Playing the hand, judging it and comparing results belong to different classes. `TexasHoldemGame` does not compute hand ranks; it passes 7 cards to `HandEvaluator`, then turns the comparison of the two returned `HandResult` objects into win, loss or tie.

```mermaid
flowchart LR
    A[Build 52 cards · shuffle<br/>Card · Deck] --> B[2 hole cards each<br/>Player]
    B --> C[Reveal 5 community cards<br/>flop · turn · river]
    C --> D[Combine 7 cards<br/>2 hole + 5 community]
    D --> E[Judge 21 five-card combos<br/>HandEvaluator · HandRank]
    E --> F[Rank, then tie-breaks<br/>HandResult.compareTo]
    F --> G[Print win · loss · tie<br/>TexasHoldemGame]
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class A,E,F mine
    class B,C,D,G plain
```

<p align="center"><sub>Thick red border = parts the records say I fixed myself or checked by tracing the execution order · gray = the remaining steps, typed after AI's explanation</sub></p>

### Work split with AI

| | Work |
|---|---|
| **AI&nbsp;coding&nbsp;tools** | Confirming that the game I described was Texas Hold'em, a draft of the reduced scope and the class diagram, explaining the build order and each method's responsibility, examples and comments for syntax I met for the first time (`Collections.shuffle` · `unmodifiableList` · `IllegalStateException` · `enum` · `Comparable`), reviewing the files I wrote and checking that they compile, one edit that changed Main's 5-card test into a 7-card test |
| **Me** | Typing and running the package and the 8 classes after understanding AI's explanations, fixing the `Card` design problem raised in an AI review, deciding how to build the 52 cards after comparing with the class code, checking the tie-break value order per rank and the 21-combination · `compareTo()` flow, leaving out `equals` · `hashCode` · `reset` from the AI draft and updating the diagram to match the code |

<p align="center"><sub>I did not ask for the whole code at once; the first prompt says, in translation, "do not build it yourself, for now I am only designing." The full prompts are in the <a href="PROMPT_LOG.md">prompt log</a> (in Korean).</sub></p>

<table>
<tr><th width="90" align="left">Situation</th><td>At first I put an array of 4 suits and an array of 13 ranks into the <code>Card</code> class as fields. One object held every possible card instead of a single card.</td></tr>
<tr><th align="left">Action</th><td>I asked AI for a review, was told that one object should represent one specific card, and rewrote <code>Card</code> myself to hold a single <code>final</code> suit and rank. Building the 52 cards moved to <code>Deck</code>.</td></tr>
<tr><th align="left">Result</th><td><code>Deck</code> builds <b>each of the 52 cards once</b> in a nested loop and shuffles. After a hand uses 9 cards, the last output line reads "덱에 남은 카드: 43" (cards left in the deck: 43).</td></tr>
</table>

## 4. Results and limits

<img src="docs/readme/judge_en.png" width="100%" alt="One hand actually run on 2026-12-24. The user got hole cards 9 of spades and queen of diamonds with community cards ace of hearts, 10 of hearts, ace of spades, king of diamonds and 2 of spades; the best 5 are ace of hearts, ace of spades, king of diamonds, queen of diamonds and 10 of hearts, one pair, tie-break values 14, 13, 12, 10. The computer got hole cards jack of hearts and 5 of clubs; its best 5 are ace of hearts, ace of spades, king of diamonds, jack of hearts and 10 of hearts, one pair, tie-break values 14, 13, 11, 10. The third value 12 beats 11, so the user wins. All 21 ways of dropping 2 of the 7 cards are judged, and for one pair the values are the pair rank followed by the other 3 cards from high to low">

<p align="center"><sub>The same hand as the output in section 2. Both hold a pair of aces, so the rank does not separate them; the third tie-break value (Q against J) decides it.</sub></p>

| Item | Result |
|---|---|
| Hand&nbsp;ranks | **9 ranks** from high card to straight flush, including the A-2-3-4-5 straight |
| Best&nbsp;5 | All **21** five-card combinations judged, with a nested loop over the 2 cards to drop |
| Ties | With the same rank, tie-break values are compared from the front; if all are equal it is a tie |
| Size | 8 classes (1 of them an enum) · 1,017 lines (341 comment-only lines · 202 blank lines included) · no third-party libraries. The records do not say which lines are AI-provided examples and comments |
| Run&nbsp;check | Compiles and runs with the two commands below (JDK 22.0.2, 2026-12-24) |

> [!WARNING]
> **Limits** — There is no betting, no chips or blinds, no multiple hands and no more than 2 players. The hand runs to the end with no input, so neither the user nor the computer makes a choice. There are no unit tests; hand ranking was checked only by running it in the console. The code was pushed in a single commit on 2026-09-22, after the assignment week (Aug 24 – 28), so the fixes are recorded in documents, not in commit history.

## 5. Review

Splitting the work into judging (`HandEvaluator`), comparing results (`HandResult`) and running the hand (`TexasHoldemGame`) showed me **why one class doing everything becomes a problem**. I also found that the class diagram AI drafted was not a fixed answer but a document to keep revising to match the implementation, dropping methods this scope does not use.

**If I did it again**, I would first write unit tests for the 9 hand ranks and the tie-breaks, and check the ranking with tests instead of reading console output.

## Code and running it

| Location | Contents |
|---|---|
| [`HandEvaluator.java`](src/hk/texasholdem/HandEvaluator.java) | Ranking 5 cards, picking the strongest 5 of 7 |
| [`HandResult.java`](src/hk/texasholdem/HandResult.java) · [`HandRank.java`](src/hk/texasholdem/HandRank.java) | Ranking result and comparison (`compareTo`) · the 9 hand ranks (enum) |
| [`Card.java`](src/hk/texasholdem/Card.java) · [`Deck.java`](src/hk/texasholdem/Deck.java) · [`Player.java`](src/hk/texasholdem/Player.java) | One card · building and shuffling 52 cards · 2 hole cards |
| [`TexasHoldemGame.java`](src/hk/texasholdem/TexasHoldemGame.java) · [`TexasHoldemMain.java`](src/hk/texasholdem/TexasHoldemMain.java) | Playing one hand and printing the winner · entry point |

```bash
javac -encoding UTF-8 -d out src/hk/texasholdem/*.java
java -Dstdout.encoding=UTF-8 -cp out hk.texasholdem.TexasHoldemMain
```

Only a JDK is needed, with no third-party libraries. The notes say it was developed on JDK 21, and I rechecked it on JDK 22.0.2 on 2026-12-24 (not run on any other version). The two options keep card symbols and Korean text from breaking in the Windows console.

## More

| Document | Contents |
|---|---|
| [Full&nbsp;project&nbsp;notes](docs/프로젝트_기록.md) | The entire previous README (full output of one hand · main classes · how it was made · use of class code · contribution statement and key code, in Korean) |
| [AI&nbsp;prompt&nbsp;log](PROMPT_LOG.md) | Full text of 4 prompts sent to AI with answer summaries, and 2 cases of asking again (in Korean) |
| [Code&nbsp;review&nbsp;·&nbsp;debugging&nbsp;log](CODE_REVIEW.md) | What was dropped from the AI draft, before and after code, structure notes per class (in Korean) |
| [Class&nbsp;diagram](docs/class-diagram.png) | Fields, methods and relations of the 8 classes |

<sub>Class materials and the instructor's code are not included · no third-party libraries or data · no license file</sub>
