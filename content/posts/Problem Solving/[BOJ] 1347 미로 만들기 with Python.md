---
author: ["Jxun-h"]
title: "[BOJ] 1347 미로 만들기 with Python"
date: "2026-12-09 17:17:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1347" target="_blank">BOJ 1347 미로 만들기</a>

<br>

### 💡 조건

1.  홍준이는 미로의 한 칸에서 **남쪽을 보고** 서 있다.

2.  움직임을 적은 문자열이 주어진다. `F` 는 앞으로 한 칸, `L` 과 `R` 은 제자리에서 90도 회전이다.

3.  홍준이가 지나간 칸은 **이동할 수 있는 칸(`.`)**, 나머지는 **벽(`#`)** 이다.

4.  문자열의 길이는 0보다 크고 50보다 작다.

5.  지도를 그려 출력한다.

6.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
RRFRF
```

#### 실행결과 1

```py
..
.#
```

#### 예제 2

```py
6
LFFRFF
```

#### 실행결과 2

```py
...
##.
##.
```

#### 예제 3

```py
14
LFLFRRFLFRRFLF
```

#### 실행결과 3

```py
#.#
...
#.#
```

#### 예제 4

```py
19
FLFRFFRFFFRFFRFLFLL
```

#### 실행결과 4

```py
#..#
....
.##.
....
```

<br>

### ⌨️ 문제 풀이

1.  미로의 크기를 모르므로 **먼저 좌표를 모두 기록하고, 나중에 지도를 만드는** 순서로 풀었다.

2.  방향은 네 개를 배열로 두고 번호로 관리한다. 남쪽을 보고 시작하므로 초기값은 2다.

    ```py
    direction = 2
    dx, dy = [-1, 0, 1, 0], [0, 1, 0, -1]
    ```

3.  `R` 은 번호를 하나 늘리고 4로 나눈 나머지를 취하며, `L` 은 하나 줄이되 0이면 3으로 돌린다.

4.  `F` 는 마지막 위치에서 현재 방향만큼 움직인 좌표를 기록한다.

    ```py
    x = pos[-1][0] + dx[direction]
    y = pos[-1][1] + dy[direction]
    pos.append((x, y))
    ```

5.  기록이 끝나면 좌표의 **최솟값과 최댓값**으로 지도의 크기를 정한다.
    시작점을 (0, 0)으로 두었기 때문에 음수 좌표가 생기는데, 최솟값만큼 빼서 0부터 시작하도록 옮긴다.

6.  전부 벽으로 채운 지도에 지나간 좌표만 `.` 으로 바꾸고 줄 단위로 출력한다.

7.  모든 행과 열에 이동할 수 있는 칸이 적어도 하나 있다고 했으므로, 좌표의 범위가 곧 지도의 크기가 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
command = stdin.readline().rstrip()
pos = [(0, 0)]
direction = 2
dx, dy = [-1, 0, 1, 0], [0, 1, 0, -1]

for c in command:
    if c == 'R':
        direction = (direction + 1) % 4

    elif c == 'L':
        direction = (direction - 1) if direction != 0 else 3

    else:
        x = pos[-1][0] + dx[direction]
        y = pos[-1][1] + dy[direction]
        pos.append((x, y))

x_sort = sorted(pos, key=lambda x: x[0])
y_sort = sorted(pos, key=lambda x: x[1])
x_min, x_max = x_sort[0][0], x_sort[-1][0]
y_min, y_max = y_sort[0][1], y_sort[-1][1]

board = [['#' for i in range(y_min, y_max + 1)] for j in range(x_min, x_max + 1)]

for i in range(len(pos)):
    pos[i] = (pos[i][0] - x_min, pos[i][1] - y_min)

for i, j in pos:
    board[i][j] = '.'

for b in board:
    print(*b, sep='')
```

<br>

### 💾 느낀점

좌표가 음수로 내려갈 수 있다는 점 때문에 지도를 먼저 만들 수 없었고, 그래서 기록을 먼저 하고 나중에 옮기는 방식을 택했다.
회전을 방향 번호의 덧셈으로 처리하는 방법은 이런 문제마다 반복해서 쓰게 되는 것 같다.
