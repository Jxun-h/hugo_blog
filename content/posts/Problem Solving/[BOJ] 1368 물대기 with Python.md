---
author: ["Jxun-h"]
title: "[BOJ] 1368 물대기 with Python"
date: "2026-12-15 21:18:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1368" target="_blank">BOJ 1368 물대기</a>

<br>

### 💡 조건

1.  논 **N개**에 물을 대려 한다. **우물을 파거나**, 이미 물이 있는 논에서 **끌어올** 수 있다.

2.  논마다 우물 비용이, 논 사이마다 연결 비용이 주어진다.

3.  모든 논에 물을 대는 **최소 비용**을 출력한다.

4.  **최소 스패닝 트리, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
5
4
4
3
0 2 2 2
2 0 3 3
2 3 0 4
2 3 4 0
```

#### 실행결과 1

```py
9
```

<br>

### ⌨️ 문제 풀이

1.  "우물을 판다"를 **가상의 0번 정점과 연결한다**고 보면,
    전체가 하나의 **최소 스패닝 트리** 문제가 된다.

    ```py
    q.append((w[i - 1], 0, i))
    ```

2.  논 사이의 연결은 그대로 간선이고, 우물은 0번과의 간선이다.

3.  간선을 **비용 순으로 정렬**해 사이클이 생기지 않는 것만 고르는 **크러스컬 알고리즘**을 썼다.

4.  사이클 판정은 **유니온 파인드**로 한다.
    두 끝의 대표가 같으면 이미 연결된 것이므로 건너뛴다.

    ```py
    if find_parent(parent, a) != find_parent(parent, b):
        union_parent(parent, a, b)
        res += cost
    ```

5.  경로 압축을 넣어 대표를 찾는 과정을 빠르게 했다.

6.  우물을 가상 정점으로 보는 발상이 없으면 "우물이냐 연결이냐"를 따로 따져야 해서 복잡해진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6)

n = int(stdin.readline())
q = []
w = []
parent = [x for x in range(n + 1)]
arr = [[0] * (n + 1) for _ in range(n + 1)]


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a > b:
        parent[a] = b
    else:
        parent[b] = a


for i in range(1, n + 1):
    w.append(int(stdin.readline()))

for i in range(1, n + 1):
    data = list(map(int, stdin.readline().split()))
    for j in range(1, n + 1):
        arr[i][j] = data[j - 1]

        if i != j:
            q.append((data[j - 1], i, j))
        else:
            q.append((w[i - 1], 0, i))

q.sort(key=lambda x: -x[0])

res = 0
while q:
    cost, a, b = q.pop()

    if find_parent(parent, a) != find_parent(parent, b):
        union_parent(parent, a, b)
        res += cost

print(res)
```

<br>

### 💾 느낀점

우물을 가상의 정점으로 바꾸는 순간 익숙한 최소 스패닝 트리로 바뀌는 것이 이 문제의 핵심이었다.
선택지가 두 종류인 문제에서 하나를 정점으로 흡수시키는 방법은 다른 문제에서도 쓸 수 있을 것 같다.
