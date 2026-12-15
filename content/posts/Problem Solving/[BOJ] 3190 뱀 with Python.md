---
author: ["Jxun-h"]
title: "[BOJ] 3190 뱀 with Python"
date: "2026-12-15 18:12:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "덱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3190" target="_blank">BOJ 3190 뱀</a>

<br>

### 💡 조건

1.  N × N 보드에서 뱀이 **오른쪽을 향한 채 맨 위 맨 왼쪽**에서 길이 1로 시작한다.

2.  매 초 머리를 다음 칸으로 옮긴다. **벽이나 자기 몸에 부딪히면 끝난다.**

3.  이동한 칸에 **사과가 있으면 꼬리는 그대로**, 없으면 꼬리 칸을 비운다.

4.  방향 변환 정보(X초 뒤에 L 또는 D로 90도 회전)가 주어질 때 **게임이 끝나는 시각**을 출력한다.

5.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
3
3 4
2 5
5 3
3
3 D
15 L
17 D
```

#### 실행결과 1

```py
9
```

#### 예제 2

```py
10
4
1 2
1 3
1 4
1 5
4
8 D
10 D
11 D
13 L
```

#### 실행결과 2

```py
21
```

#### 예제 3

```py
10
5
1 5
1 3
1 2
1 6
1 7
4
8 D
10 D
11 D
13 L
```

#### 실행결과 3

```py
13
```

<br>

### ⌨️ 문제 풀이

1.  뱀의 몸은 **머리에서 늘고 꼬리에서 줄어든다.** 양쪽 끝을 다루므로 `deque` 를 썼다.

2.  보드에 사과는 1, 뱀이 있는 칸은 9로 표시했다.
    머리가 갈 칸이 9면 자기 몸이므로 그 시각에 끝난다.

    ```py
    if board[x][y] == 9:
        return game_time
    ```

3.  좌표가 보드를 벗어나는 경우도 같은 자리에서 확인한다.

4.  이동한 칸에 사과가 없으면 꼬리를 하나 빼고 그 칸을 0으로 되돌린다.
    사과가 있으면 빼지 않아 길이가 1 늘어난다.

    ```py
    a, b = snake.popleft()
    board[a][b] = 0
    ```

5.  방향은 **오른쪽·아래·왼쪽·위** 순으로 배열에 담아 두고,
    D면 인덱스를 1 늘리고 L이면 1 줄여 **네 방향을 돌게** 했다.

6.  방향 변환 정보를 모두 쓰고 나면 마지막 방향으로 계속 간다.
    그 구간은 뒤쪽 반복문이 맡고, 벽이나 몸에 부딪히는 순간 시각을 돌려준다.

7.  방향 변환은 "X초가 끝난 뒤"이므로, **X초까지 이동을 먼저 끝내고** 방향을 바꾼다.
    순서를 바꾸면 한 칸씩 어긋난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n = int(stdin.readline())
board = [[0] * n for _ in range(n)]

for _ in range(int(stdin.readline())):
    a, b = map(int, stdin.readline().split())
    board[a - 1][b - 1] = 1

dx = [0, 1, 0, -1]
dy = [1, 0, -1, 0]


def solutions():
    x, y = 0, 0
    board[x][y] = 9
    snake = deque()
    snake.append([x, y])
    game_time = 0
    direction = 0
    for _ in range(int(stdin.readline())):
        turn_second, turn_direction = stdin.readline().rstrip().split()
        turn_second = int(turn_second)

        while game_time != turn_second:
            game_time += 1
            x += dx[direction]
            y += dy[direction]

            if x >= n or y >= n or x < 0 or y < 0:
                return game_time

            if board[x][y] == 9:
                return game_time

            snake.append([x, y])

            if board[x][y] == 1:
                board[x][y] = 9
            else:
                board[x][y] = 9
                a, b = snake.popleft()
                board[a][b] = 0

        if turn_direction == "D":
            direction += 1
            if direction > 3:
                direction = 0

        elif turn_direction == "L":
            direction -= 1
            if direction < 0:
                direction = 3

    while board[x][y] != 9 or x < n or y < n or x > 0 or y > 0:
        game_time += 1
        x += dx[direction]
        y += dy[direction]

        if board[x][y] == 9 or x >= n or y >= n or x < 0 or y < 0:
            return game_time

        board[x][y] = 9
        snake.append([x, y])

        if board[x][y] != 1:
            a, b = snake.popleft()
            board[a][b] = 0

    return game_time


print(solutions())
```

<br>

### 💾 느낀점

머리와 꼬리를 동시에 다뤄야 해서 덱이 딱 맞는 문제였다.
방향 전환 시점을 "X초가 끝난 뒤"로 정확히 맞추는 부분에서 한 번 헤맸고, 결국 이동을 먼저 끝내는 순서로 정리했다.
