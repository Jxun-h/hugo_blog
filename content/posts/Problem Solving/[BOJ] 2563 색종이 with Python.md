---
author: ["Jxun-h"]
title: "[BOJ] 2563 색종이 with Python"
date: "2026-12-15 17:50:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2563" target="_blank">BOJ 2563 색종이</a>

<br>

### 💡 조건

1.  한 변이 100인 흰 도화지에 한 변이 10인 검은 색종이를 여러 장 붙인다.

2.  색종이를 붙인 위치는 **왼쪽 변까지의 거리와 아래쪽 변까지의 거리**로 주어진다.

3.  색종이가 붙은 **검은 영역의 넓이**를 출력한다. 색종이는 겹칠 수 있다.

4.  색종이 수는 100 이하이고, 도화지 밖으로 나가지 않는다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3 7
15 7
5 2
```

#### 실행결과 1

```py
260
```

<br>

### ⌨️ 문제 풀이

1.  겹치는 부분을 빼고 더하려 하면 경우가 많아진다.
    대신 **도화지를 1칸짜리 격자로 두고 칠한 칸을 세면** 겹침이 저절로 해결된다.

2.  도화지가 100 × 100이므로 101 × 101 크기의 2차원 리스트를 만들어 두었다.

    ```py
    board = [[0] * 101 for _ in range(101)]
    ```

3.  색종이마다 시작 위치에서 10칸씩 1로 칠한다. 이미 1인 칸을 다시 칠해도 값은 1이다.

    ```py
    for i in range(l, l + 10):
        for j in range(b, b + 10):
            board[i][j] = 1
    ```

4.  마지막에 줄마다 1의 개수를 세어 더하면 넓이가 된다.

5.  칠하는 칸이 색종이당 100개, 색종이가 100장이라 전체 작업량이 작다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

board = [[0] * 101 for _ in range(101)]
answer = 0

for _ in range(int(stdin.readline())):
    l, b = map(int, stdin.readline().split())

    for i in range(l, l + 10):
        for j in range(b, b + 10):
            board[i][j] = 1

for arr in board:
    answer += arr.count(1)

print(answer)
```

<br>

### 💾 느낀점

겹치는 넓이를 계산으로 빼려다가 격자를 칠하는 방식으로 바꾸니 생각할 것이 사라졌다.
문제 크기가 작을 때는 영리한 식보다 전부 칠해 보는 쪽이 빠르고 틀릴 구석도 적다.
