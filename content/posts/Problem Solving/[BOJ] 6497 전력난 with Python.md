---
author: ["Jxun-h"]
title: "[BOJ] 6497 전력난 with Python"
date: "2026-12-15 22:10:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6497" target="_blank">BOJ 6497 전력난</a>

<br>

### 💡 조건

1.  집과 길의 정보가 주어진다. 길에는 **유지비(길이)** 가 있다.

2.  모든 집이 **불 켜진 길만으로 왕래 가능**하도록 하면서 **절약할 수 있는 최대 액수**를 구한다.

3.  **최소 스패닝 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 11
0 1 7
0 3 5
1 2 8
1 3 9
1 4 7
2 4 5
3 4 15
3 5 6
4 5 8
4 6 9
5 6 11
0 0
```

#### 실행결과 1

```py
51
```

<br>

### ⌨️ 문제 풀이

1.  모든 집이 이어져 있어야 하므로 **최소 스패닝 트리**를 남기면 된다.

2.  절약액은 **전체 길이 합에서 트리의 길이 합을 뺀 값**이다.

3.  크러스컬로 짧은 길부터 고르며 사이클이 생기지 않는 것만 남긴다.

4.  유니온 파인드로 사이클을 판정하고, 경로 압축을 넣었다.

5.  입력이 0 0으로 끝날 때까지 여러 테스트 케이스를 처리한다.

6.  "남길 것"이 아니라 **"뺄 것"** 을 묻는다는 점만 주의하면 평범한 최소 스패닝 트리다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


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


def solution(n, m):
    parent = [0] * n
    for i in range(n):
        parent[i] = i

    arr = []

    for _ in range(m):
        a, b, c = map(int, stdin.readline().split())
        arr.append((c, a, b))

    arr.sort()
    total, res = 0, 0

    for b in arr:
        cost, x, y = b
        total += cost

        if find_parent(parent, x) != find_parent(parent, y):
            res += cost
            union_parent(parent, x, y)

    return total - res


while 1:
    N, M = map(int, stdin.readline().split())

    if N == 0 and M == 0:
        break

    print(solution(N, M))
```

<br>

### 💾 느낀점

묻는 것이 트리의 합이 아니라 절약액이라, 전체 합을 따로 구해 두는 한 줄이 더 필요했다.
최소 스패닝 트리 문제는 결국 "무엇을 남기고 무엇을 뺄지"를 정확히 읽는 데서 갈린다.
