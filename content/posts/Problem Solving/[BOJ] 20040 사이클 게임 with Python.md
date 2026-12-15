---
author: ["Jxun-h"]
title: "[BOJ] 20040 사이클 게임 with Python"
date: "2026-12-15 23:38:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분리 집합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20040" target="_blank">BOJ 20040 사이클 게임</a>

<br>

### 💡 조건

1.  점 n개에 선분을 하나씩 그어 가며, **처음으로 사이클이 생기는 순간**을 찾는다.

2.  그 차례의 번호를 출력하고, 끝까지 사이클이 없으면 **0** 을 출력한다.

3.  **분리 집합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 5
0 1
1 2
2 3
5 4
0 4
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
6 5
0 1
1 2
1 3
0 3
4 5
```

#### 실행결과 2

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  선분을 그을 때 두 끝점이 **이미 같은 덩어리에 있으면** 사이클이 생긴다.

2.  그래서 **유니온 파인드**로 합쳐 가며, 대표가 같은 경우를 찾으면 된다.

    ```py
    if find_parent(parent, a) == find_parent(parent, b):
        print(i + 1)
    ```

3.  찾는 즉시 그 차례의 번호를 출력하고 끝낸다.

4.  끝까지 그런 경우가 없으면 0을 출력한다.

5.  경로 압축을 넣어 대표 찾기를 빠르게 했다.

6.  선분이 교차해도 상관없다는 조건이 있어, **점의 좌표는 전혀 쓰지 않는다.**

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10**8)
n, m = map(int, stdin.readline().split())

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


for i in range(m):
    a, b = map(int, stdin.readline().split())
    if find_parent(parent, a) != find_parent(parent, b):
        union_parent(parent, a, b)
    else:
        print(i + 1)
        exit()

print(0)
```

<br>

### 💾 느낀점

좌표가 주어지지만 전혀 쓰지 않아도 된다는 점이 이 문제에서 가장 재미있는 부분이었다.
"사이클이 생기는 순간"이 곧 유니온 파인드에서 합치기에 실패하는 순간이라는 대응이 깔끔했다.
