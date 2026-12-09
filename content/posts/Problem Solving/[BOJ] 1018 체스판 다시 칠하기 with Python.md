---
author: ["Jxun-h"]
title: "[BOJ] 1018 체스판 다시 칠하기 with Python"
date: "2026-12-09 10:58:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1018" target="_blank">BOJ 1018 체스판 다시 칠하기</a>

<br>

### 💡 조건

1.  M×N 보드에서 **8×8 크기**를 잘라 체스판으로 만든다.

2.  체스판은 **변을 공유하는 두 칸의 색이 달라야** 하고, 가능한 모양은
    맨 왼쪽 위가 흰색인 경우와 검은색인 경우 **두 가지**뿐이다.

3.  다시 칠해야 하는 **정사각형 개수의 최솟값**을 구한다.

4.  N과 M은 8 이상 50 이하다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 8
WBWBWBWB
BWBWBWBW
WBWBWBWB
BWBBBWBW
WBWBWBWB
BWBWBWBW
WBWBWBWB
BWBWBWBW
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
10 13
BBBBBBBBWBWBW
BBBBBBBBBWBWB
BBBBBBBBWBWBW
BBBBBBBBBWBWB
BBBBBBBBWBWBW
BBBBBBBBBWBWB
BBBBBBBBWBWBW
BBBBBBBBBWBWB
WWWWWWWWWWBWB
WWWWWWWWWWBWB
```

#### 실행결과 2

```py
12
```

#### 예제 3

```py
8 8
BWBWBWBW
WBWBWBWB
BWBWBWBW
WBWBWBWB
BWBWBWBW
WBWBWBWB
BWBWBWBW
WBWBWBWB
```

#### 실행결과 3

```py
0
```

#### 예제 4

```py
9 23
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBB
BBBBBBBBBBBBBBBBBBBBBBW
```

#### 실행결과 4

```py
31
```

<br>

### ⌨️ 문제 풀이

1.  보드가 50×50 이하라 **잘라 낼 수 있는 8×8 창을 전부 확인해도** 된다.
    창의 개수는 최대 43×43 정도다.

2.  시작 위치를 옮겨 가며 8×8 부분을 떼어 낸다.

    ```py
    test_board_1 = [item[j:j + 8] for item in board[i:i + 8]]
    ```

3.  체스판 모양이 두 가지이므로 **같은 창을 두 벌 복사**해 각각 흰색 시작·검은색 시작으로 맞춰 본다.

    ```py
    test_board_2 = [item[:] for item in test_board_1]
    res = min(res, check(test_board_1, 'W'), check(test_board_2, 'B'))
    ```

4.  `check()` 는 기준 색에서 출발해 칸을 훑으면서,
    **오른쪽과 아래쪽 이웃이 자기와 같은 색이면 뒤집어 칠하고** 횟수를 센다.

    ```py
    if pre_color == test_board[i][j + 1]:
        temp += 1
        test_board[i][j + 1] = 'W' if pre_color == 'B' else 'B'
    ```

5.  한 칸을 지날 때마다 기준 색을 뒤집고, 줄이 바뀌면 **앞 줄의 첫 칸 색을 보고** 다시 정한다.

6.  창을 복사해 두었기 때문에 칠하는 과정이 원래 보드를 건드리지 않는다.

7.  모든 창과 두 경우 중 가장 작은 값이 답이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
board = []
for i in range(n):
    board.append(list(stdin.readline().rstrip()))

res = int(1e9)


def check(test_board, pre_color):
    temp = 0

    if test_board[0][0] != pre_color:
        test_board[0][0] = pre_color
        temp += 1

    for i in range(0, 8):
        if i > 0:
            pre_color = 'W' if test_board[i-1][0] == 'B' else 'B'
        for j in range(0, 8):
            if j < 7:
                if pre_color == test_board[i][j + 1]:
                    temp += 1
                    test_board[i][j + 1] = 'W' if pre_color == 'B' else 'B'

            if i < 7:
                if pre_color == test_board[i + 1][j]:
                    temp += 1
                    test_board[i + 1][j] = 'W' if pre_color == 'B' else 'B'

            pre_color = 'W' if pre_color == 'B' else 'B'

    return temp


for i in range(0, n - 7):
    for j in range(0, m - 7):
        test_board_1 = [item[j:j + 8] for item in board[i:i + 8]]
        test_board_2 = [item[:] for item in test_board_1]
        res = min(res, check(test_board_1, 'W'), check(test_board_2, 'B'))

print(res)
```

<br>

### 💾 느낀점

"가능한 체스판이 두 가지뿐"이라는 조건이 탐색량을 절반 이하로 묶어 주는 문제였다.
창을 떼어 낼 때 리스트를 복사하지 않으면 앞선 시도가 뒤 시도를 망가뜨리는데, 그 부분이 가장 조심스러웠다.
