---
author: ["Jxun-h"]
title: "[BOJ] 16235 나무 재테크 with Python"
date: "2026-12-10 09:40:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16235" target="_blank">BOJ 16235 나무 재테크</a>

<br>

### 💡 조건

1.  N×N 땅의 모든 칸에 양분이 **5씩** 들어 있고, 나무 M그루의 위치와 나이가 주어진다.

2.  **봄**에는 나무가 자기 나이만큼 양분을 먹고 나이가 1 증가한다. 한 칸에 여러 그루면 **어린 나무부터** 먹고, 못 먹는 나무는 즉시 죽는다.

3.  **여름**에는 죽은 나무가 **나이의 절반(내림)** 만큼 양분으로 바뀐다.

4.  **가을**에는 나이가 **5의 배수**인 나무가 인접한 여덟 칸에 나이 1인 나무를 번식시킨다.

5.  **겨울**에는 칸마다 정해진 양 A[r][c] 만큼 양분이 추가된다.

6.  K년이 지난 뒤 **살아 있는 나무의 수**를 출력한다.

7.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1 1
1
1 1 1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
1 1 4
1
1 1 1
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
5 2 1
2 3 2 3 2
2 3 2 3 2
2 3 2 3 2
2 3 2 3 2
2 3 2 3 2
2 1 3
3 2 3
```

#### 실행결과 3

```py
2
```

#### 예제 4

```py
5 2 2
2 3 2 3 2
2 3 2 3 2
2 3 2 3 2
2 3 2 3 2
2 3 2 3 2
2 1 3
3 2 3
```

#### 실행결과 4

```py
15
```

<br>

### ⌨️ 문제 풀이

1.  한 칸에 여러 나무가 있고 **어린 순서로** 양분을 먹으므로, 칸마다 나이를 **정렬된 상태로** 들고 있어야 한다.

2.  어린 나무가 번식으로 계속 생기는데 이들은 나이가 1이라 가장 어리다.
    그래서 칸마다 `deque` 를 두고 **새 나무는 앞쪽에** 넣었다.

    ```py
    tree_data[nx][ny].appendleft(1)
    ```

3.  이렇게 하면 따로 정렬하지 않아도 항상 어린 순서가 유지된다.

4.  봄과 여름은 한 함수에서 처리한다. 앞에서부터 먹이다가 **처음으로 못 먹는 나무를 만나면**, 그 뒤는 전부 죽은 나무로 옮긴다.

    ```py
    if tree_data[i][j][k] > arr[i][j]:
        for p in range(k, length):
            dead_trees[i][j].append(tree_data[i][j].pop())
        break
    ```

5.  나이 순으로 정렬돼 있으므로 하나가 못 먹으면 그 뒤는 모두 못 먹는다. 이 성질 덕분에 한 번에 끊을 수 있다.

6.  죽은 나무는 나이를 2로 나눠 양분에 더한다.

7.  가을과 겨울도 한 함수에서 처리한다. 나이가 5의 배수면 여덟 방향에 나무를 더하고, 마지막에 칸마다 양분을 더한다.

8.  K년을 돌고 나면 칸마다 남은 나무의 수를 모두 더해 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n, m, k = map(int, stdin.readline().split())
arr = [[5] * (n + 1) for _ in range(n + 1)]
water = [[-1] * (n + 1)]

dx, dy = [-1, -1, -1, 0, 0, 1, 1, 1], [-1, 0, 1, -1, 1, -1, 0, 1]

for _ in range(n):
    water.append([-1] + list(map(int, stdin.readline().split())))

tree_data = [[deque() for _ in range(n + 1)] for _ in range(n + 1)]
dead_trees = [[list() for _ in range(n + 1)] for _ in range(n + 1)]

for _ in range(m):
    x, y, olds = map(int, stdin.readline().rstrip().split())
    tree_data[x][y].append(olds)


def sp_sm():
    for i in range(1, n + 1):
        for j in range(1, n + 1):
            length = len(tree_data[i][j])
            for k in range(length):
                if tree_data[i][j][k] > arr[i][j]:
                    for p in range(k, length):
                        dead_trees[i][j].append(tree_data[i][j].pop())
                    break
                else:
                    arr[i][j] -= tree_data[i][j][k]
                    tree_data[i][j][k] += 1

    for i in range(1, n + 1):
        for j in range(1, n + 1):
            while dead_trees[i][j]:
                arr[i][j] += (dead_trees[i][j].pop() // 2)


def fa_wi():
    for i in range(1, n + 1):
        for j in range(1, n + 1):
            length = len(tree_data[i][j])
            for k in range(length):
                if tree_data[i][j][k] % 5 == 0:
                    for p in range(8):
                        nx, ny = dx[p] + i, dy[p] + j
                        if 1 <= nx <= n and 1 <= ny <= n:
                            tree_data[nx][ny].appendleft(1)
            arr[i][j] += water[i][j]


for year in range(1, k + 1):
    # spring, summer
    sp_sm()

    # fall, winter
    fa_wi()


ans = 0
for i in range(1, n + 1):
    for j in range(1, n + 1):
        ans += len(tree_data[i][j])

print(ans)
```

<br>

### 💾 느낀점

규칙이 네 계절로 길게 적혀 있지만, 결국 **칸마다 나이를 정렬 상태로 유지하는 것**이 전부인 문제였다.
매번 정렬하면 시간이 모자라는데, 새로 나는 나무가 항상 가장 어리다는 점 덕분에 덱 앞쪽에 넣는 것으로 해결됐다.
