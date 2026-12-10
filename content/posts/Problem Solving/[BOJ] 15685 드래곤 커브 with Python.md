---
author: ["Jxun-h"]
title: "[BOJ] 15685 드래곤 커브 with Python"
date: "2026-12-10 09:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15685" target="_blank">BOJ 15685 드래곤 커브</a>

<br>

### 💡 조건

1.  드래곤 커브는 **시작 점·시작 방향·세대**로 정해진다. 0세대는 길이 1인 선분이다.

2.  다음 세대는 이전 세대를 **끝 점 기준 시계 방향 90도 회전**시켜 끝에 이어 붙인 것이다.

3.  방향은 0: →, 1: ↑, 2: ←, 3: ↓ 이고, 좌표는 0 이상 100 이하다.

4.  커브를 모두 그린 뒤, **네 꼭짓점이 모두 커브에 포함되는 1×1 정사각형의 개수**를 출력한다.

5.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3 3 0 1
4 2 1 3
4 2 2 1
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
4
3 3 0 1
4 2 1 3
4 2 2 1
2 7 3 4
```

#### 실행결과 2

```py
11
```

#### 예제 3

```py
10
5 5 0 0
5 6 0 0
5 7 0 0
5 8 0 0
5 9 0 0
6 5 0 0
6 6 0 0
6 7 0 0
6 8 0 0
6 9 0 0
```

#### 실행결과 3

```py
8
```

#### 예제 4

```py
4
50 50 0 10
50 50 1 10
50 50 2 10
50 50 3 10
```

#### 실행결과 4

```py
1992
```

<br>

### ⌨️ 문제 풀이

1.  드래곤 커브는 방향의 나열로 볼 수 있고, **다음 세대는 지금 방향들을 뒤에서부터 읽으며 1씩 더한 것**을 이어 붙인 것이다.

    ```py
    for i in range(len(curve)):
        next_curve.append((curve[-i-1] + 1) % 4)

    curve.extend(next_curve)
    ```

2.  이 규칙만 알면 회전을 좌표로 계산할 필요 없이 방향 목록만 늘려 가면 된다.

3.  세대마다 길이가 두 배가 되므로 10세대여도 1024개 남짓이라 부담이 없다.

4.  방향 목록이 완성되면 시작 점부터 한 칸씩 따라가며 지나간 좌표를 격자에 표시한다.

5.  마지막으로 격자를 훑으며 **(i, j)·(i+1, j)·(i, j+1)·(i+1, j+1) 네 점이 모두 표시된** 자리를 센다.

    ```py
    if board[i + 1][j] and board[i][j + 1] and board[i + 1][j + 1]:
        ans += 1
    ```

6.  좌표가 0부터 100까지라 격자는 101 × 101 로 잡았다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
board = [[0] * 101 for _ in range(101)]
direction = [(1, 0), (0, -1), (-1, 0), (0, 1)]

for _ in range(n):
    x, y, d, g = map(int, stdin.readline().split())

    board[x][y] = 1
    curve = [d]

    for _ in range(g):
        next_curve = []
        for i in range(len(curve)):
            next_curve.append((curve[-i-1] + 1) % 4)

        curve.extend(next_curve)

    for i in curve:
        dx, dy = direction[i]
        nx, ny = x + dx, y + dy
        board[nx][ny] = 1
        x, y = nx, ny

ans = 0
for i in range(100):
    for j in range(100):
        if board[i][j]:
            if board[i + 1][j] and board[i][j + 1] and board[i + 1][j + 1]:
                ans += 1

print(ans)
```

<br>

### 💾 느낀점

회전을 좌표로 다루려다 방향 목록의 규칙을 찾고 나서 훨씬 쉬워졌다.
도형 문제라도 좌표가 아니라 명령의 나열로 보면 단순해지는 경우가 있다는 걸 배운 문제였다.
