---
author: ["Jxun-h"]
title: "[BOJ] 2638 치즈 with Python"
date: "2026-12-07 17:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2638" target="_blank">BOJ 2638 치즈</a>

<br>

### 💡 조건

1.  N × M 의 모눈종이 위에 아주 얇은 치즈가 표시되어 있다. N은 세로 격자의 수이고 M은 가로 격자의 수이다.

2.  치즈 격자의 4변 중에서 **적어도 2변 이상이 실내온도의 공기와 접촉한 것**은 정확히 **한 시간** 만에 녹아 없어진다.

3.  **치즈 내부에 있는 공간은 치즈 외부 공기와 접촉하지 않는 것**으로 가정한다.  
    그러나 한 시간 후 이 공간으로 외부 공기가 유입되면 그때부터는 접촉한 것으로 본다.

4.  모눈종이의 **맨 가장자리에는 치즈가 놓이지 않는 것**으로 가정한다.

5.  첫째 줄에 N, M (5 ≤ N, M ≤ 100)이 주어지고, 그다음 N개의 줄에 치즈가 있는 부분은 1, 없는 부분은 0으로 주어진다.

6.  주어진 치즈가 모두 녹아 없어지는 데 걸리는 **정확한 시간**을 출력한다.

7.  **BFS, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 9
0 0 0 0 0 0 0 0 0
0 0 0 1 1 0 0 0 0
0 0 0 1 1 0 1 1 0
0 0 1 1 1 1 1 1 0
0 0 1 1 1 1 1 0 0
0 0 1 1 0 1 1 0 0
0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  이 문제의 핵심은 **"바깥 공기"와 "치즈 속 빈 공간"을 구분하는 것**이다.  
    둘 다 값이 0이지만 치즈를 녹이는 건 바깥 공기뿐이다.

2.  구분하는 방법은 간단하다. **(0, 0)에서 BFS 로 퍼뜨려서 닿는 0만 바깥 공기**다.  
    가장자리에는 치즈가 없다고 했으니 (0, 0)은 항상 공기다.

3.  `fresh_air()` 가 그 역할을 한다. 닿은 칸은 `graph` 에 **-1** 로 표시해 둔다.  
    0과 구분되는 값이라 뒤에서 세기 편하다.

    ```py
    q.append((nx, ny))
    graph[nx][ny] = -1
    ```

4.  바깥 공기를 다 칠한 다음, 치즈 칸(값 1)마다 네 방향을 보면서 **-1 이 몇 개인지** 센다.

5.  `cnt >= 2` 인 칸만 `check_list` 에 모은다.  
    **모아 두고 나중에 한꺼번에 지우는 게 중요하다.** 발견하는 즉시 지우면 같은 시간에 녹지 않아야 할 치즈가 연쇄로 녹아 버린다.

    ```py
    for x, y in check_list:
        graph[x][y] = 0
    ```

6.  한 번 돌 때마다 `res` 를 1 늘린다. 이것이 흐른 시간이다.

7.  `check()` 는 치즈가 하나라도 남았는지 본다. 남아 있으면 `while` 을 한 바퀴 더 돈다.

8.  지워진 치즈 칸은 0이 되고, 다음 바퀴의 `fresh_air()` 에서 바깥 공기가 그 자리로 흘러들어 -1 이 된다.  
    문제에서 말한 "한 시간 후 외부 공기가 유입되는" 상황이 자연스럽게 처리된다.

9.  최악의 경우에도 한 바퀴에 치즈가 최소 한 칸은 사라지므로 반복이 1만 번을 넘지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n, m = map(int, stdin.readline().strip().split())
graph = []
for x in range(n):
    data = list(map(int, stdin.readline().strip().split()))
    graph.append(data)


dx, dy = [1, 0, 0, -1], [0, -1, 1, 0]


def fresh_air():
    q = deque()
    q.append((0, 0))

    visited = [[0] * m for _ in range(n)]
    graph[0][0] = -1

    while q:
        x, y = q.popleft()
        for i in range(4):
            nx, ny = dx[i] + x, dy[i] + y
            if (nx < 0 or ny < 0 or nx >= n or ny >= m) or (graph[nx][ny] == 1 or visited[nx][ny]):
                continue
            q.append((nx, ny))
            graph[nx][ny] = -1
            visited[nx][ny] = 1


def check():
    for i in range(n):
        for j in range(m):
            if graph[i][j] == 1:
                return False
    return True


res = 0
while not check():
    fresh_air()
    check_list = []

    for x in range(n):
        for y in range(m):
            if graph[x][y] == 1:
                cnt = 0
                for i in range(4):
                    nx, ny = dx[i] + x, dy[i] + y
                    if nx < 0 or ny < 0 or nx >= n or ny >= m:
                        continue
                    if graph[nx][ny] == -1:
                        cnt += 1

                if cnt >= 2:
                    check_list.append((x, y))

    for x, y in check_list:
        graph[x][y] = 0

    res += 1

print(res)
```

<br>

### 💾 느낀점

1.  **같은 0이라도 바깥 공기와 내부 공간은 다르다**는 걸 알아채는 게 전부였다.  
    그림만 봤을 때는 왜 가운데 치즈가 안 녹는지 이해가 안 갔다.

2.  녹을 치즈를 **모아 뒀다가 한 번에 지우는** 건 시뮬레이션 문제에서 늘 나오는 함정이다.  
    바로 지우면 한 시간 안에 두 겹이 녹아 버린다.

3.  바깥 공기를 -1 로 칠해 두니 치즈의 1, 빈칸의 0과 섞이지 않아 편했다.  
    값을 세 가지로 나눈 게 코드를 읽기 쉽게 만들어 줬다.

4.  매 시간마다 `fresh_air()` 를 처음부터 다시 돌리는 게 낭비처럼 보였는데,  
    치즈가 녹으면서 **공기가 닿는 범위가 통째로 바뀌기** 때문에 어쩔 수 없었다.
