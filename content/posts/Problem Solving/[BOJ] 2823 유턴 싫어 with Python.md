---
author: ["Jxun-h"]
title: "[BOJ] 2823 유턴 싫어 with Python"
date: "2026-12-15 21:56:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2823" target="_blank">BOJ 2823 유턴 싫어</a>

<br>

### 💡 조건

1.  마을 지도가 주어진다. `.` 은 길, 그 밖은 길이 아니다.

2.  **막다른 길**(이어진 길이 하나뿐인 칸)이 있는지 판정한다.

3.  없으면 **0**, 있으면 **1** 을 출력한다.

4.  **BFS, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 3
XXX
X.X
X.X
XXX
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
5 5
XX.XX
X...X
.....
X...X
XX.XX
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
3 9
...XXX...
.X.....X.
...XXX...
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  막다른 길은 **이웃한 길 칸이 1개 이하**인 칸이다. 그 조건만 보면 된다.

    ```py
    if cnt < 2:
        return 1
    ```

2.  제출한 코드는 길 칸 하나에서 **BFS로 이어진 덩어리를 훑으며** 그런 칸을 찾는다.

3.  막다른 길이 없는 덩어리를 찾으면 0을 출력하고 끝낸다.
    모든 시작점에서 막다른 길이 나오면 1을 출력한다.

4.  사실 BFS 없이 **모든 길 칸의 이웃 수만 세어도** 같은 판정이 된다.
    막다른 길의 정의가 한 칸의 성질이기 때문이다.

5.  마을이 여러 덩어리로 나뉘어 있다면 이 코드는 **먼저 확인한 덩어리의 결과**를 따르게 된다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

r, c = map(int, stdin.readline().split())
arr, roads, dx, dy = [], [], [1, 0, 0, -1], [0, 1, -1, 0]
for i in range(r):
    data = list(stdin.readline().rstrip())
    arr.append(data)
    for j in range(c):
        if data[j] == '.':
            roads.append((i, j))


def solve(x, y):
    q = deque()
    q.append((x, y))
    visited = set()

    while q:
        x, y = q.popleft()
        cnt = 0
        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if -1 < nx < r and -1 < ny < c:
                if arr[nx][ny] == '.':
                    cnt += 1

                    if (nx, ny) not in visited:
                        visited.add((nx, ny))
                        q.append((nx, ny))

        if cnt < 2:
            return 1

    return 0


for x, y in roads:
    if solve(x, y) == 0:
        print(0)
        exit()
print(1)
```

<br>

### 💾 느낀점

막다른 길의 정의를 다시 읽어 보면 한 칸의 이웃 수만 보면 되는데, 탐색으로 접근해 코드가 길어졌다.
조건을 "전체 구조"가 아니라 "한 칸의 성질"로 바꿔 읽으면 훨씬 간단해지는 문제였다.
