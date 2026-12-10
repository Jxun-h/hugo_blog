---
author: ["Jxun-h"]
title: "[BOJ] 1388 바닥 장식 with Python"
date: "2026-12-10 09:00:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1388" target="_blank">BOJ 1388 바닥 장식</a>

<br>

### 💡 조건

1.  방 바닥의 세로 크기 N과 가로 크기 M이 주어진다. (N, M ≤ 50)

2.  바닥 장식이 `-` 와 `|` 로만 이루어져 주어진다.

3.  **같은 행에서 이어진 `-`** 는 하나의 판자이고, **같은 열에서 이어진 `|`** 도 하나의 판자다.

4.  필요한 **나무 판자의 개수**를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 4
----
----
----
----
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
6 9
-||--||--
--||--||-
|--||--||
||--||--|
-||--||--
--||--||-
```

#### 실행결과 2

```py
31
```

#### 예제 3

```py
7 8
--------
|------|
||----||
|||--|||
||----||
|------|
--------
```

#### 실행결과 3

```py
13
```

#### 예제 4

```py
10 10
||-||-|||-
||--||||||
-|-|||||||
-|-||-||-|
||--|-||||
||||||-||-
|-||||||||
||||||||||
||---|--||
-||-||||||
```

#### 실행결과 4

```py
41
```

<br>

### ⌨️ 문제 풀이

1.  판자를 세는 일은 **이어진 덩어리를 세는 일**과 같다.
    아직 세지 않은 칸을 만나면 그 칸이 속한 판자를 통째로 표시하고 개수를 하나 늘린다.

2.  방문 여부를 담을 배열을 1로 채워 두고, 처리한 칸을 0으로 바꾼다.

    ```py
    visited = [[1] * m for _ in range(n)]
    ```

3.  `-` 를 만나면 **같은 행에서 오른쪽으로** 이어지는 동안 표시한다.

    ```py
    for i in range(y + 1, m):
        if board[x][i] == '-':
            visited[x][i] = 0
        else:
            break
    ```

4.  `|` 는 **같은 열에서 아래쪽으로** 같은 방식으로 표시한다.

5.  왼쪽 위부터 차례로 훑기 때문에, 아직 표시되지 않은 칸은 항상 그 판자의 **시작 칸**이다.
    그래서 한 방향으로만 퍼뜨려도 빠짐없이 세어진다.

6.  두 함수 모두 1을 돌려주어 호출한 자리에서 개수를 더하도록 했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
board = []
for _ in range(n):
    board.append(list(stdin.readline().rstrip()))


def row(x, y):
    visited[x][y] = 0
    for i in range(y + 1, m):
        if board[x][i] == '-':
            visited[x][i] = 0
        else:
            break
    return 1


def col(x, y):
    for i in range(x + 1, n):
        if board[i][y] == '|':
            visited[i][y] = 0
        else:
            break
    return 1


answer = 0
visited = [[1] * m for _ in range(n)]
for i in range(n):
    for j in range(m):
        if visited[i][j] == 1:
            if board[i][j] == '-':
                answer += row(i, j)
            else:
                answer += col(i, j)

print(answer)
```

<br>

### 💾 느낀점

연결 요소를 세는 문제지만 방향이 한쪽으로 고정이라 탐색을 쓸 필요가 없었다.
왼쪽 위부터 훑으면 처음 만나는 칸이 곧 판자의 시작이라는 점이 이 풀이의 바탕이다.
