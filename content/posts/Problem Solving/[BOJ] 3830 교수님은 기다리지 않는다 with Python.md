---
author: ["Jxun-h"]
title: "[BOJ] 3830 교수님은 기다리지 않는다 with Python"
date: "2026-12-15 22:03:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분리 집합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3830" target="_blank">BOJ 3830 교수님은 기다리지 않는다</a>

<br>

### 💡 조건

1.  두 샘플의 **무게 차이**를 기록하는 연산과, 두 샘플의 차이를 **묻는 연산**이 섞여 들어온다.

2.  알 수 있으면 차이를, 모르면 `UNKNOWN` 을 출력한다.

3.  **분리 집합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 2
! 1 2 1
? 1 2
2 2
! 1 2 1
? 2 1
4 7
! 1 2 100
? 2 3
! 2 3 100
? 2 3
? 1 3
! 4 3 150
? 4 1
0 0
```

#### 실행결과 1

```py
1
-1
UNKNOWN
100
200
-50
```

<br>

### ⌨️ 문제 풀이

1.  **가중치를 가진 유니온 파인드**를 쓴다.
    각 원소가 **대표로부터 얼마나 무거운지**를 함께 들고 다니는 방식이다.

2.  대표를 찾을 때 경로를 압축하면서 **누적 거리를 더해 준다.**

    ```py
    r = find(parent[x])
    dist[x] += dist[parent[x]]
    parent[x] = r
    ```

3.  합칠 때는 두 대표 사이의 차이를 계산해 넣는다.

    ```py
    dist[yroot] = (dist[x] + k) - dist[y]
    ```

4.  질문에 답할 때는 **두 원소의 대표가 같은지** 보고, 같으면 거리의 차이를 출력한다.

5.  대표가 다르면 두 샘플을 잇는 기록이 없다는 뜻이라 `UNKNOWN` 이다.

6.  경로 압축을 할 때 거리까지 함께 갱신해야 한다는 점이 일반 유니온 파인드와 다르다.

<br>

### 🖥 소스 코드

```py
import sys
input = sys.stdin.readline
sys.setrecursionlimit(10**6)
def find(x):
    if x == parent[x]:
        return x
    else:
        r = find(parent[x])
        dist[x] += dist[parent[x]]
        parent[x] = r
        return parent[x]
def union(x, y, k):
    xroot = parent[x]
    yroot = parent[y]
    if xroot != yroot:
        parent[yroot] = xroot
        dist[yroot] = (dist[x] + k) - dist[y]
while True:
    n, m = map(int, input().split())
    if n == 0 and m == 0:
        break
    parent = [i for i in range(n + 1)]
    dist = [0 for i in range(n + 1)]
    for i in range(m):
        a = list(map(str, input().split()))
        find(int(a[1]))
        find(int(a[2]))
        if a[0] == "!":
            union(int(a[1]), int(a[2]), int(a[3]))
        else:
            if parent[int(a[1])] == parent[int(a[2])]:
                print(dist[int(a[2])] - dist[int(a[1])])
            else:
                print("UNKNOWN")
```

<br>

### 💾 느낀점

유니온 파인드에 가중치를 얹는 형태라, 기본형을 알고 있어도 거리 갱신에서 한 번 막혔다.
"대표로부터의 상대 거리"로 생각을 고정하고 나서야 합치기와 찾기가 정리됐다.
