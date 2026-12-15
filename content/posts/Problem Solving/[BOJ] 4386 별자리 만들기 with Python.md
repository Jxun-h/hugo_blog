---
author: ["Jxun-h"]
title: "[BOJ] 4386 별자리 만들기 with Python"
date: "2026-12-15 22:03:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4386" target="_blank">BOJ 4386 별자리 만들기</a>

<br>

### 💡 조건

1.  평면에 별 n개가 있다. 두 별을 잇는 선의 비용은 **두 점 사이의 거리**다.

2.  모든 별이 이어지도록 하는 **최소 비용**을 출력한다.

3.  소수점 둘째 자리까지 출력한다.

4.  **최소 스패닝 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1.0 1.0
2.0 2.0
2.0 4.0
```

#### 실행결과 1

```py
3.41
```

<br>

### ⌨️ 문제 풀이

1.  모든 별 쌍의 거리를 구해 간선으로 두고 **최소 스패닝 트리**를 만든다.

    ```py
    dist = (abs(x2 - x1) ** 2 + abs(y2 - y1) ** 2) ** 0.5
    stars.append((dist, i, j))
    ```

2.  간선을 거리 순으로 정렬한 뒤, **사이클이 생기지 않는 것만** 고른다.

3.  사이클 판정은 유니온 파인드로 한다.

4.  좌표가 실수라 거리도 실수이고, 합도 실수로 쌓인다.

5.  1774(우주신과의 교감)와 같은 구조이고, 미리 연결된 쌍이 없다는 점만 다르다.

6.  점이 n개면 간선이 n²/2개라, n이 커지면 프림 알고리즘이 더 유리하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = [[int(1e9)] * n for _ in range(n)]
xy = []
res = 0
stars = []

for _ in range(n):
    x, y = map(float, stdin.readline().split())
    xy.append((x, y))

for i in range(n):
    x1, y1 = xy[i]
    for j in range(i + 1, n):
        x2, y2 = xy[j]
        dist = (abs(x2 - x1) ** 2 + abs(y2 - y1) ** 2) ** 0.5
        arr[i][j] = dist
        arr[j][i] = dist

        stars.append((dist, i, j))

stars.sort()
parent = [x for x in range(n)]


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a < b:
        parent[a] = b
    else:
        parent[b] = a


for dist, i, j in stars:
    if find_parent(parent, i) != find_parent(parent, j):
        union_parent(parent, i, j)
        res += dist

print(round(res, 2))
```

<br>

### 💾 느낀점

좌표가 주어지는 최소 스패닝 트리 문제의 기본형이라, 간선을 만드는 부분만 다르고 나머지는 같았다.
모든 쌍을 간선으로 만드는 방식은 점이 많아지면 부담이 된다는 점도 함께 적어 두었다.
