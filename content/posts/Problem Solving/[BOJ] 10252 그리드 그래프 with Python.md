---
author: ["Jxun-h"]
title: "[BOJ] 10252 그리드 그래프 with Python"
date: "2026-12-09 11:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10252" target="_blank">BOJ 10252 그리드 그래프</a>

<br>

### 💡 조건

1.  m × n **토로이드 그리드**는 격자의 양 끝이 이어져 있어, 각 행과 각 열이 사이클을 이룬다.

2.  **모든 정점을 정확히 한 번씩 지나는 사이클**을 찾아 출력한다.

3.  해가 있으면 첫 줄에 1을 쓰고, 이어서 정점을 지나는 순서대로 출력한다.

4.  3 ≤ m, n ≤ 100 이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 4
3 3
```

#### 실행결과 1

```py
1
(0, 0)
(0, 1)
(0, 2)
(0, 3)
(1, 3)
(1, 2)
(1, 1)
(2, 1)
(2, 2)
(2, 3)
(2, 0)
(1, 0)
1
(0, 0)
(0, 1)
(0, 2)
(1, 2)
(1, 1)
(2, 1)
(2, 2)
(2, 0)
(1, 0)
```

<br>

### ⌨️ 문제 풀이

1.  탐색으로 사이클을 찾을 필요는 없다.
    격자의 양 끝이 이어져 있으므로 **지그재그로 훑고 마지막에 0열로 돌아오는 경로**를 항상 만들 수 있다.

2.  짝수 행은 왼쪽에서 오른쪽으로, 홀수 행은 오른쪽에서 왼쪽으로 간다.

    ```py
    if x % 2 == 0:
        for j in range(y, m):
            route.append((x, j))
    ```

3.  홀수 행에서는 **0열을 남겨 두고** 1열까지만 내려온다.
    돌아올 통로로 0열을 비워 두는 것이다.

    ```py
    limit = -1 if x == n - 1 else 0
    ```

4.  마지막 행에서만 0열까지 내려가고, 거기서부터 **0열을 따라 위로 올라오며** 사이클을 닫는다.

    ```py
    start = n - 2 if n % 2 == 0 else n - 1
    for i in range(start, 0, -1):
        route.append((i, 0))
    ```

5.  행의 개수가 짝수인지 홀수인지에 따라 돌아오기 시작하는 행이 달라진다.

6.  답이 여러 개일 수 있는 문제라 예제와 경로가 달라도 된다.

7.  좌표를 튜플 그대로 출력해서 쉼표 뒤에 공백이 들어가는데, 그대로 제출해 정답 처리됐다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    n, m = map(int, stdin.readline().split())
    route = []
    x, y = 0, 0

    while x < n:
        if x % 2 == 0:
            for j in range(y, m):
                route.append((x, j))
            y = m - 1
            x += 1
        else:
            limit = -1 if x == n - 1 else 0

            for j in range(y, limit, -1):
                route.append((x, j))
            x += 1
            y = 1

    start = n - 2 if n % 2 == 0 else n - 1
    for i in range(start, 0, -1):
        route.append((i, 0))

    print(1)
    print(*route, sep='\n')
```

<br>

### 💾 느낀점

탐색 문제처럼 보이지만 **항상 되는 경로를 하나 만들어 내면** 끝나는 구성 문제였다.
돌아올 길로 한 열을 비워 두는 아이디어 하나로 전체가 정리돼서, 그림을 그려 본 것이 큰 도움이 됐다.
