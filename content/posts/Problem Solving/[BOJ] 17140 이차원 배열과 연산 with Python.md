---
author: ["Jxun-h"]
title: "[BOJ] 17140 이차원 배열과 연산 with Python"
date: "2026-12-09 09:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17140" target="_blank">BOJ 17140 이차원 배열과 연산</a>

<br>

### 💡 조건

1.  3×3 배열에 1초마다 연산이 적용된다.
    **행 개수 ≥ 열 개수**면 모든 행을 정렬하는 **R 연산**, 아니면 모든 열을 정렬하는 **C 연산**이다.

2.  정렬은 **등장 횟수가 커지는 순**, 같으면 **수가 커지는 순**이고,
    결과는 **(수, 등장 횟수)** 쌍을 차례로 넣는다. 0은 세지 않는다.

3.  행이나 열의 길이가 달라지면 **가장 긴 쪽에 맞춰 0으로 채우고**,
    길이가 100을 넘으면 **앞의 100개만** 남긴다.

4.  A[r][c]가 k가 되는 최소 시간을 출력하고, 100초가 지나도 안 되면 -1을 출력한다.

5.  **정렬, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2 2
1 2 1
2 1 3
3 3 3
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
1 2 1
1 2 1
2 1 3
3 3 3
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
1 2 3
1 2 1
2 1 3
3 3 3
```

#### 실행결과 3

```py
2
```

#### 예제 4

```py
1 2 4
1 2 1
2 1 3
3 3 3
```

#### 실행결과 4

```py
52
```

<br>

### ⌨️ 문제 풀이

1.  R 연산과 C 연산은 **방향만 다르고 하는 일이 같다.**
    그래서 R만 구현하고 C는 **배열을 전치해 R을 돌린 뒤 되돌린다.**

    ```py
    board = list(map(list, zip(*board)))
    R(board)
    board = list(map(list, zip(*board)))
    ```

2.  R 연산은 행마다 `Counter` 로 센 뒤 **0을 지우고** (횟수, 수) 순으로 정렬한다.
    그리고 (수, 횟수) 쌍을 펼쳐 다시 행으로 만든다.

    ```py
    X = Counter(array[i])
    del X[0]
    X = list(X.items())
    X.sort(key=lambda x: (x[1], x[0]))
    ```

3.  길이 제한이 100인데 한 쌍이 두 칸을 차지하므로 **쌍 기준으로는 50개**까지다.

4.  행마다 길이가 달라지므로 가장 긴 행에 맞춰 0을 덧붙여 직사각형을 유지한다.

5.  배열이 줄어들어 **A[r][c]가 범위를 벗어날 수 있다.**
    그래서 값을 확인하기 전에 인덱스 범위를 먼저 본다.

    ```py
    if r < len(board) and c < len(board[0]):
        if board[r][c] == k:
            return time
    ```

<br>

### 🖥 소스 코드

```py
from collections import Counter
from functools import reduce


def R(array):
    mx = 0
    for i in range(len(array)):
        X = Counter(array[i])

        del X[0]

        X = list(X.items())
        X.sort(key=lambda x: (x[1], x[0]))

        if len(X) > 50:
            X = X[:50]

        array[i] = reduce(lambda x, y: list(x) + list(y), X[1:], list(X[0]))
        mx = max(mx, len(array[i]))

    for i in range(len(array)):
        if len(array[i]) < mx:
            array[i].extend([0] * (mx - len(array[i])))


def solve():
    r, c, k = map(int, input().split())
    r, c = r - 1, c - 1

    board = [list(map(int, input().split())) for _ in range(3)]
    time = 0

    if r < len(board) and c < len(board[0]):
        if board[r][c] == k:
            return time

    while True:
        if len(board) >= len(board[0]):
            R(board)

        else:
            board = list(map(list, zip(*board)))
            R(board)
            board = list(map(list, zip(*board)))
        time += 1

        if time > 100:
            return -1

        if r < len(board) and c < len(board[0]):
            if board[r][c] == k:
                return time


print(solve())
```

<br>

### 💾 느낀점

지문이 길지만 요구사항을 하나씩 함수로 옮기면 되는 문제였다.
**전치해서 같은 함수를 재사용**하는 부분이 코드를 절반으로 줄여 줬다.
