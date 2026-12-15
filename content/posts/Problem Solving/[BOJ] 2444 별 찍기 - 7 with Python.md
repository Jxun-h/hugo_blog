---
author: ["Jxun-h"]
title: "[BOJ] 2444 별 찍기 - 7 with Python"
date: "2026-12-15 17:35:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2444" target="_blank">BOJ 2444 별 찍기 - 7</a>

<br>

### 💡 조건

1.  예제를 보고 규칙을 찾아 별을 찍는다.

2.  위쪽은 별이 1개에서 2N-1개까지 늘어나고, 아래쪽은 다시 1개까지 줄어드는 **마름모** 모양이다.

3.  별은 가운데를 기준으로 대칭이고, N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
    *
   ***
  *****
 *******
*********
 *******
  *****
   ***
    *
     
      
```

<br>

### ⌨️ 문제 풀이

1.  5번(2442)과 6번(2443)을 **위아래로 붙인** 모양이다.

2.  위쪽 절반은 2442와 같다. 공백 `n - (step + 1)` 개와 별 `stars` 개를 찍고 2씩 늘린다.

3.  위쪽이 끝나면 `stars` 가 2N+1까지 올라가 있으므로, 아래쪽을 시작하기 전에 4를 빼서
    **가운데 줄 바로 다음 줄의 별 개수**로 맞춘다.

    ```py
    stars -= 4
    ```

4.  아래쪽은 공백을 한 칸씩 늘리며 별을 2개씩 줄인다.
    위쪽과 공백 식이 한 칸 어긋나 `n+1 - step` 을 썼다.

5.  반복 범위를 넉넉히 잡아 **뒤에 공백만 남은 줄이 두 줄** 붙지만,
    채점에서 줄 끝 공백과 빈 줄을 무시하므로 통과했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

stars = 1
for step in range(0, n):
    print(' ' * (n - (step + 1)) + '*' * stars)
    stars += 2

stars -= 4

for step in reversed(range(n+1)):
    print(' ' * (n+1 - step) + '*' * stars)
    stars -= 2
```

<br>

### 💾 느낀점

위아래를 따로 만들고 이어 붙이는 방식이라 가운데 줄에서 별 개수를 맞추는 부분이 제일 헷갈렸다.
`stars -= 4` 처럼 숫자를 직접 보정하는 코드는 나중에 보면 이유가 바로 떠오르지 않아 주석이 아쉽다.
