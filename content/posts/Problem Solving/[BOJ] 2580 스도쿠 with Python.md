---
author: ["Jxun-h"]
title: "[BOJ] 2580 스도쿠 with Python"
date: "2026-12-08 09:05:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2580" target="_blank">BOJ 2580 스도쿠</a>

<br>

### 💡 조건

1.  가로, 세로 각각 9개씩 총 81개의 칸으로 이루어진 정사각형 판에서 진행되는 스도쿠다.

2.  각각의 **가로줄과 세로줄**에는 1부터 9까지의 숫자가 **한 번씩만** 나타나야 한다.

3.  굵은 선으로 구분되어 있는 **3 × 3 정사각형** 안에도 1부터 9까지의 숫자가 한 번씩만 나타나야 한다.

4.  아홉 줄에 걸쳐 한 줄에 9개씩 숫자가 **한 칸씩 띄워서** 주어진다. 빈 칸은 **0** 이다.

5.  모든 빈 칸이 채워진 최종 모습을 출력한다.

6.  스도쿠 판을 규칙대로 채울 수 없는 경우의 입력은 주어지지 않는다.

7.  **백트래킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 3 5 4 6 9 2 7 8
7 8 2 1 0 5 6 0 9
0 6 0 2 7 8 1 3 5
3 2 1 0 4 6 8 9 7
8 0 4 9 1 3 5 0 6
5 9 6 8 2 0 4 1 3
9 1 7 6 5 2 0 8 0
6 0 3 7 0 1 9 5 2
2 5 8 3 9 4 7 6 0
```

#### 실행결과 1

```py
1 3 5 4 6 9 2 7 8
7 8 2 1 3 5 6 4 9
4 6 9 2 7 8 1 3 5
3 2 1 5 4 6 8 9 7
8 7 4 9 1 3 5 2 6
5 9 6 8 2 7 4 1 3
9 1 7 6 5 2 3 8 4
6 4 3 7 8 1 9 5 2
2 5 8 3 9 4 7 6 1
```

<br>

### ⌨️ 문제 풀이

1.  입력을 받으면서 **0인 칸의 좌표를 `zero_xy` 에 모아 둔다.**  
    채워야 할 칸만 따로 들고 있으면 매번 보드를 훑을 필요가 없다.

    ```py
    if data[j] == 0:
        zero_xy.append((i, j))
    ```

2.  검사는 세 함수로 나눴다. **행·열·3×3 박스**를 각각 확인한다.

3.  `check_row(x, i)` 는 x행에 i가 이미 있는지 본다. 행 하나만 훑으면 된다.

4.  `check_col(y, i)` 는 y열을 세로로 훑는다.

5.  `chekc_33_box(x, y, i)` 는 좌표를 3의 배수로 내려 박스의 왼쪽 위를 찾고 거기서 3 × 3 을 본다.

    ```py
    nx, ny = x // 3 * 3, y // 3 * 3
    ```

6.  `solve(cnt)` 는 `zero_xy` 의 `cnt` 번째 빈 칸을 채운다.  
    세 검사를 모두 통과한 숫자만 넣고 다음 칸으로 내려간다.

    ```py
    if check_row(x, i) and check_col(y, i) and chekc_33_box(x, y, i):
        board[x][y] = i
        solve(cnt + 1)
        board[x][y] = 0
    ```

7.  **실패하고 돌아오면 0으로 되돌린다.** 이 한 줄이 백트래킹이다.

8.  `cnt` 가 빈 칸 개수와 같아지면 전부 채운 것이므로 출력하고 `exit()` 로 끝낸다.  
    답이 하나라도 나오면 더 볼 이유가 없다.

9.  검사 표를 따로 두지 않고 매번 보드를 훑는 방식이라 코드는 단순하지만 비교 횟수는 더 많다.  
    빈 칸이 아주 많은 입력에서는 표를 쓰는 쪽이 유리하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

board = []
zero_xy = []

for i in range(9):
    data = list(map(int, stdin.readline().split()))
    board.append(data)
    for j in range(9):
        if data[j] == 0:
            zero_xy.append((i, j))


def check_row(x, i):
    for k in board[x]:
        if i == k:
            return False
    return True


def check_col(y, i):
    for k in range(9):
        if board[k][y] == i:
            return False
    return True


def chekc_33_box(x, y, i):
    nx, ny = x // 3 * 3, y // 3 * 3
    for k in range(3):
        for p in range(3):
            if board[k + nx][p + ny] == i:
                return False

    return True


def solve(cnt):
    if cnt == len(zero_xy):
        for r in board:
            print(*r)
        exit()

    for i in range(1, 10):
        x = zero_xy[cnt][0]
        y = zero_xy[cnt][1]

        if check_row(x, i) and check_col(y, i) and chekc_33_box(x, y, i):
            board[x][y] = i
            solve(cnt + 1)
            board[x][y] = 0


solve(0)
```

<br>

### 💾 느낀점

1.  검사 함수를 **행·열·박스 셋으로 나눠 쓰니** 조건문이 한눈에 읽혔다.  
    한 함수에 다 넣었으면 지저분해졌을 것이다.

2.  빈 칸 좌표를 미리 모아 두는 것만으로도 코드가 많이 간단해졌다.  
    다음 빈 칸을 찾으려고 보드를 다시 훑을 필요가 없다.

3.  답을 찾자마자 `exit()` 로 끝내는 게 중요했다.  
    그냥 `return` 하면 위에서 계속 다른 값을 시도해서 답이 여러 번 출력된다.

4.  같은 스도쿠라도 검사 표를 쓰느냐 매번 훑느냐에 따라 속도 차이가 꽤 난다.  
    이 문제는 빈 칸이 적어서 훑는 방식으로도 충분했다.
