---
author: ["Jxun-h"]
title: "[BOJ] 1780 종이의 개수 with Python"
date: "2026-12-15 21:31:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분할 정복", "재귀", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1780" target="_blank">BOJ 1780 종이의 개수</a>

<br>

### 💡 조건

1.  N × N 종이의 각 칸에 **-1, 0, 1** 중 하나가 적혀 있다.

2.  종이가 **모두 같은 수**면 그대로 쓰고, 아니면 **9등분**해 같은 과정을 반복한다.

3.  최종적으로 남는 **-1, 0, 1 종이의 개수**를 각각 출력한다.

4.  **분할 정복, 재귀 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9
0 0 0 1 1 1 -1 -1 -1
0 0 0 1 1 1 -1 -1 -1
0 0 0 1 1 1 -1 -1 -1
1 1 1 0 0 0 0 0 0
1 1 1 0 0 0 0 0 0
1 1 1 0 0 0 0 0 0
0 1 -1 0 1 -1 0 1 -1
0 -1 1 0 1 -1 0 1 -1
0 1 -1 1 0 -1 0 1 -1
```

#### 실행결과 1

```py
10
12
11
```

<br>

### ⌨️ 문제 풀이

1.  종이 전체가 같은 수인지 먼저 확인한다.
    한 줄씩 **그 수의 개수가 변의 길이와 같은지** 보면 된다.

    ```py
    for i in range(mode):
        if board[i].count(chk) != mode:
            tf = False
    ```

2.  모두 같으면 1을 돌려주고 끝낸다.

3.  아니면 **가로세로 3등분**해 아홉 조각으로 나눠 각각 다시 확인한다.

4.  크기가 1이면 그 칸의 값과 같은지 보고 끝낸다.

5.  -1, 0, 1 각각에 대해 따로 세어 세 줄로 출력한다.

6.  조각을 **슬라이싱으로 새로 만들면** 메모리를 더 쓰므로, 좌표 범위만 넘기는 방식이 가볍다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = []
for i in range(n):
    arr.append(list(map(int, stdin.readline().split())))


def solve(board, chk, mode):
    res = 0
    if mode == 1:
        return 1 if board[0][0] == chk else 0

    tf = True
    for i in range(mode):
        if board[i].count(chk) != mode:
            tf = False
            break

    if tf:
        return 1
    else:
        res += solve([item[:(mode // 3)] for item in board[:(mode // 3)]], chk, mode // 3)
        res += solve([item[:(mode // 3)] for item in board[(mode // 3):(mode // 3) * 2]], chk, mode // 3)
        res += solve([item[:(mode // 3)] for item in board[(mode // 3) * 2:]], chk, mode // 3)

        res += solve([item[(mode // 3):(mode // 3) * 2] for item in board[:(mode // 3)]], chk, mode // 3)
        res += solve([item[(mode // 3):(mode // 3) * 2] for item in board[(mode // 3):(mode // 3) * 2]], chk, mode // 3)
        res += solve([item[(mode // 3):(mode // 3) * 2] for item in board[(mode // 3) * 2:]], chk, mode // 3)

        res += solve([item[(mode // 3) * 2:] for item in board[:(mode // 3)]], chk, mode // 3)
        res += solve([item[(mode // 3) * 2:] for item in board[(mode // 3):(mode // 3) * 2]], chk, mode // 3)
        res += solve([item[(mode // 3) * 2:] for item in board[(mode // 3) * 2:]], chk, mode // 3)

    return res


answer = []
for v in [-1, 0, 1]:
    res = 0
    l = solve(arr, v, n)
    print(l)
```

<br>

### 💾 느낀점

2차원 분할 정복의 기본 형태라, 9등분하는 인덱스를 정확히 쓰는 것이 전부였다.
조각마다 새 리스트를 만드는 대신 범위를 넘기는 쪽이 낫다는 점은 코드를 다시 보며 눈에 들어왔다.
