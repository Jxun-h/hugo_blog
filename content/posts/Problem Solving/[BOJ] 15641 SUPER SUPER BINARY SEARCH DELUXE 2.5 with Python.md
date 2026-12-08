---
author: ["Jxun-h"]
title: "[BOJ] 15641 SUPER SUPER BINARY SEARCH DELUXE 2.5 with Python"
date: "2026-12-08 09:56:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15641" target="_blank">BOJ 15641 SUPER SUPER BINARY SEARCH DELUXE 2.5: THE LEGEND OF THE GOLDEN MAZASSUMNIDA, EPISODE 2: THE MAZWAETL UNIVERSE, PART 2: THE PARALLEL UNIVERSE AND THE LOST MAZASSUMNIDA: GAME OF THE YEAR EDITION</a>

<br>

### 💡 조건

1.  문제의 정식 제목은 아래와 같다.

    > SUPER SUPER BINARY SEARCH DELUXE 2.5: THE LEGEND OF THE GOLDEN MAZASSUMNIDA, EPISODE 2: THE MAZWAETL UNIVERSE, PART 2: THE PARALLEL UNIVERSE AND THE LOST MAZASSUMNIDA: GAME OF THE YEAR EDITION

2.  **1 이상 100 이하의 자연수를 출력한다.** 단, 하나의 자연수만 정답이다.

3.  **정답은 맞은 사람이 나타날 때마다 바뀐다.**

4.  정답보다 **작은 수**를 출력하면 **33% 부근**에서 「틀렸습니다」를 받는다.

5.  정답보다 **큰 수**를 출력하면 **66% 부근**에서 「틀렸습니다」를 받는다.

6.  입력은 없다.

7.  **이분 탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
(입력 없음)
```

#### 실행결과 1

```py
83
```

<br>

### ⌨️ 문제 풀이

1.  **코드로 푸는 문제가 아니다.** 채점 결과를 보고 사람이 직접 범위를 좁히는 문제다.

2.  정답이 1 이상 100 이하이므로 **제출 자체가 이분 탐색의 한 단계**가 된다.

3.  먼저 가운데인 50을 낸다. 결과를 보고 다음 범위를 정한다.

4.  **33%% 부근에서 틀리면 내가 낸 수가 작다**는 뜻이므로 범위를 위로 올린다.

5.  **66%% 부근에서 틀리면 내가 낸 수가 크다**는 뜻이므로 범위를 아래로 내린다.

6.  구간이 100이므로 **많아야 7번**이면 답에 닿는다. `log₂(100) ≈ 6.6` 이다.

7.  입력이 없고 출력만 하면 되므로 소스는 **숫자 한 줄**이면 된다.  
    그래서 파이썬이 아니라 **Text 언어로 제출**했다.

8.  주의할 점은 **정답이 맞은 사람이 나올 때마다 바뀐다**는 것이다.  
    아래 `83` 은 내가 맞췄을 때의 값이고, 지금 제출하면 맞지 않는다.

9.  결국 이 문제가 묻는 건 **"이분 탐색을 손으로 해 봤는가"** 다.

<br>

### 🖥 소스 코드

```py
83
```

<br>

### 💾 느낀점

1.  **채점 결과 자체가 비교 연산**인 문제는 처음이었다.  
    33%% 와 66%% 라는 두 지점이 각각 `<` 와 `>` 역할을 한다.

2.  코드를 한 줄도 안 쓰고 이분 탐색을 한 셈이라 오히려 원리가 선명하게 남았다.

3.  7번이면 끝난다는 걸 알고 시작하니 제출할 때마다 범위를 적어 가며 좁힐 수 있었다.  
    감으로 찍었으면 훨씬 오래 걸렸을 것이다.

4.  정답이 계속 바뀌는 문제라 이 글의 `83` 은 기록일 뿐이다.  
    제목 길이만큼이나 장난기 있는 문제였다.
