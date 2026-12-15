---
author: ["Jxun-h"]
title: "[BOJ] 2357 최솟값과 최댓값 with Python"
date: "2026-12-15 21:51:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "세그먼트 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2357" target="_blank">BOJ 2357 최솟값과 최댓값</a>

<br>

### 💡 조건

1.  수 N개가 주어지고, 질의마다 **구간의 최솟값과 최댓값**을 함께 출력한다.

2.  N은 100,000 이하, 질의는 100,000개 이하다.

3.  **세그먼트 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 4
75
30
100
38
50
51
52
20
81
5
1 10
3 5
6 9
8 10
```

#### 실행결과 1

```py
5 100
38 100
20 81
5 81
```

<br>

### ⌨️ 문제 풀이

1.  최솟값과 최댓값을 각각 구해야 하므로 **세그먼트 트리를 두 개** 만들었다.

    ```py
    xtree[i] = max(xtree[i * 2], xtree[i * 2 + 1])
    mtree[i] = min(mtree[i * 2], mtree[i * 2 + 1])
    ```

2.  초기값은 최솟값 트리는 아주 큰 수로, 최댓값 트리는 아주 작은 수로 채웠다.
    리프에 값이 없는 자리가 결과에 영향을 주지 않게 하기 위해서다.

3.  질의는 두 트리에서 각각 구해 한 줄에 출력한다.

4.  노드에 (최솟값, 최댓값) 쌍을 함께 담아 **트리 하나로** 만들 수도 있다.

5.  두 연산 모두 로그 시간이라 질의가 10만 개여도 견딘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

inf = int(1e9)
n, m = map(int, stdin.readline().split())
mtree = [inf for _ in range(n * 4)]
xtree = [-inf for _ in range(n * 4)]
x = 1
while x < n:
    x *= 2

for i in range(n):
    data = int(stdin.readline())
    mtree[x + i] = data
    xtree[x + i] = data

for i in range(x - 1, 0, -1):
    xtree[i] = max(xtree[i * 2], xtree[i * 2 + 1])
    mtree[i] = min(mtree[i * 2], mtree[i * 2 + 1])


def find(l, r, mode):
    l += x
    r += x
    res = inf if mode == 0 else -inf

    while l <= r:
        if l % 2 == 1:
            res = min(res, mtree[l]) if mode == 0 else max(res, xtree[l])

        if r % 2 == 0:
            res = min(res, mtree[r]) if mode == 0 else max(res, xtree[r])

        l = (l + 1) // 2
        r = (r - 1) // 2

    return res


for _ in range(m):
    a, b = map(int, stdin.readline().split())
    print(find(a - 1, b - 1, 0), find(a - 1, b - 1, 1))
```

<br>

### 💾 느낀점

같은 트리 구조에 연산만 바꿔 두 개를 만들면 되는 문제라, 세그먼트 트리의 틀을 다시 쓰는 연습이 됐다.
초기값을 어느 쪽으로 채워야 하는지는 연산에 따라 달라서, 그 부분만 바꿔 주면 된다.
