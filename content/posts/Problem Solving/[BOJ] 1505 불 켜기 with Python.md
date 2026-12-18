---
author: ["Jxun-h"]
title: "[BOJ] 1505 불 켜기 with Python"
date: "2026-12-18 11:46:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "비트마스킹", "브루트포스", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1505" target="_blank">BOJ 1505 불 켜기</a>

<br>

### 💡 조건

1.  **N × M** (1 ≤ N, M ≤ 8) 보드의 각 칸에 켜진 전구(`*`) 또는 꺼진 전구(`.`)가 주어진다.

2.  한 전구를 만지면 **자기 자신과 인접한 8방향(3 × 3 영역)** 의 전구 상태가 모두 반전된다.

3.  모든 전구를 켜기 위한 **최소 터치 횟수**를 출력하고, 불가능하면 `-1` 을 출력한다.

4.  **비트마스킹, 브루트포스, 그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
**.
**.
..*
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
1 2
.*
```

#### 실행결과 2

```py
-1
```

#### 예제 3

```py
5 5
*****
*...*
*...*
*...*
*****
```

#### 실행결과 3

```py
1
```

#### 예제 4

```py
4 4
*...
**..
..**
...*
```

#### 실행결과 4

```py
10
```

<br>

### ⌨️ 문제 풀이

1.  각 행에서 꺼진 전구(`.`)의 위치를 비트 `1` 로 표시한 정수 배열 `board` 로 변환한다.

2.  한 행에서 누르는 비트 패턴 `press` 가 만들어 내는 가로 방향 반전 효과는 `effect = (press ^ (press << 1) ^ (press >> 1)) & MASK` 이며, 이 효과는 **바로 위 행·현재 행·바로 아래 행에 동일하게** 적용된다.  
    따라서 모든 `press` (`0 ~ 2^M - 1`)를 미리 순회해 각 `effect` 를 만드는 최소 버튼 수 `cost[effect]` 를 전처리한다.

    ```py
    for press in range(LIMIT):
        effect = (press ^ (press << 1) ^ (press >> 1)) & MASK
        cost[effect] = min(cost[effect], press.bit_count())
    ```

3.  첫 번째 행의 효과 `first` 를 고정하면, `row` 행의 남은 꺼진 전구 상태 `nxt = board[row] ^ prev ^ cur` 를 끌 수 있는 건 오직 `row + 1` 행의 효과뿐이므로 다음 행의 효과가 `nxt` 로 **유일하게 결정**된다.

    ```py
    for row in range(n):
        nxt = board[row] ^ prev ^ cur
        if row == n - 1:
            if nxt == 0:
                answer = min(answer, total)
            break
        if cost[nxt] == INF:
            break
        total += cost[nxt]
        prev, cur = cur, nxt
    ```

4.  마지막 행(`n - 1`)까지 내려왔을 때 `nxt == 0` 이면 모든 전구가 켜진 것이므로 `answer` 를 갱신하고, 가능한 경우가 없으면 `-1` 을 출력한다.

<br>

### 🖥 소스 코드

```py
import sys

input = sys.stdin.readline

n, m = map(int, input().split())

board = [
    sum(1 << j for j, c in enumerate(input().strip()) if c == '.')
    for _ in range(n)
]

LIMIT = 1 << m
MASK = LIMIT - 1
INF = float('inf')

cost = [INF] * LIMIT

for press in range(LIMIT):
    effect = (press ^ (press << 1) ^ (press >> 1)) & MASK

    cost[effect] = min(cost[effect], press.bit_count())

answer = INF

for first in range(LIMIT):
    if cost[first] == INF:
        continue

    prev = 0
    cur = first
    total = cost[first]

    for row in range(n):
        nxt = board[row] ^ prev ^ cur

        if row == n - 1:
            if nxt == 0:
                answer = min(answer, total)
            break

        if cost[nxt] == INF:
            break

        total += cost[nxt]
        prev, cur = cur, nxt

print(-1 if answer == INF else answer)
```

<br>

### 💾 느낀점

3×3 반전이 행 단위로 보면 위·현재·아래 세 행에 같은 1차원 마스크 `effect` 를 XOR하는 구조라는 점을 잡으니 문제가 확 줄어들었다.
같은 `effect` 를 만드는 여러 `press` 중 최소 비트 수를 `cost` 배열에 미리 담아 두니, 첫 행의 효과만 전수 탐색하면 나머지 행은 선형으로 결정됐다.
