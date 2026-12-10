---
author: ["Jxun-h"]
title: "[BOJ] 16918 봄버맨 with Python"
date: "2026-12-10 09:45:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16918" target="_blank">BOJ 16918 봄버맨</a>

<br>

### 💡 조건

1.  R×C 격자에 폭탄(`O`)과 빈 칸(`.`)이 주어진다.

2.  1초에는 아무것도 하지 않고, **다음 1초에는 빈 칸에 모두 폭탄을 설치**한다.

3.  그다음 1초에는 **3초 전에 설치된 폭탄이 모두 폭발**해 자기 칸과 인접한 네 칸을 파괴한다. 연쇄 반응은 없다.

4.  설치와 폭발을 N초가 될 때까지 반복한 뒤의 격자 상태를 출력한다.

5.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 7 3
.......
...O...
....O..
.......
OO.....
OO.....
```

#### 실행결과 1

```py
OOO.OOO
OO...OO
OOO...O
..OO.OO
...OOOO
...OOOO
```

#### 예제 2

```py
6 7 4
.......
...O...
....O..
.......
OO.....
OO.....
```

#### 실행결과 2

```py
OOOOOOO
OOOOOOO
OOOOOOO
OOOOOOO
OOOOOOO
OOOOOOO
```

#### 예제 3

```py
6 7 5
.......
...O...
....O..
.......
OO.....
OO.....
```

#### 실행결과 3

```py
.......
...O...
....O..
.......
OO.....
OO.....
```

<br>

### ⌨️ 문제 풀이

1.  규칙을 보면 **짝수 초에는 설치, 홀수 초에는 폭발**이 일어난다. 1초는 아무 일도 없다.

    ```py
    if time % 2 == 0:
        install_bomb()

    elif time % 2 == 1:
        bomb(pre, now)
    ```

2.  폭발하는 것은 **3초 전에 설치된 폭탄**이므로, 설치 시점이 다른 두 묶음을 따로 들고 있어야 한다.
    처음부터 있던 폭탄을 `pre`, 이번에 설치한 폭탄을 `now` 로 두었다.

3.  폭발이 끝나면 이번에 설치한 묶음이 다음 차례가 되므로 `pre` 와 `now` 를 넘겨준다.

4.  폭발은 자기 칸과 인접한 네 칸을 빈 칸으로 바꾼다. 이때 **인접한 칸의 폭탄도 함께 파괴**되므로 집합에서도 빼 준다.

    ```py
    if board[nx][ny] == 'O':
        board[nx][ny] = '.'
        now.discard((nx, ny))
    ```

5.  연쇄 반응이 없다고 했으므로 파괴된 폭탄을 다시 터뜨리지 않는다.

6.  마지막에 격자를 줄 단위로 이어 붙여 출력한다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin


r, c, n = map(int, stdin.readline().split())
board = []
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]
pre = set()
now = set()
for i in range(r):
    data = list(stdin.readline().rstrip())
    for j in range(c):
        if data[j] == 'O':
            pre.add((i, j))
    board.append(data)


def install_bomb():
    for i in range(r):
        for j in range(c):
            if board[i][j] == '.':
                board[i][j] = 'O'
                now.add((i, j))


def bomb(bombs, now):
    for x, y in bombs:
        board[x][y] = '.'
        for i in range(4):
            nx = x + dx[i]
            ny = y + dy[i]
            if -1 < nx < r and -1 < ny < c:
                if board[nx][ny] == 'O':
                    board[nx][ny] = '.'
                    now.discard((nx, ny))


for time in range(1, n + 1):
    if time == 1:
        continue

    if time % 2 == 0:
        install_bomb()

    elif time % 2 == 1:
        bomb(pre, now)
        pre = now
        now = set()

for i in board:
    print(*i, sep='')
```

<br>

### 💾 느낀점

시간이 흐르는 규칙이 주기적이라, 짝수·홀수로 나누면 반복이 단순해지는 문제였다.
어느 묶음이 이번에 터질 폭탄인지 추적하는 부분이 핵심이었고, 거기서 한 번 꼬이면 전부 어긋난다.
