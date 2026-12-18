---
author: ["Jxun-h"]
title: "[BOJ] 1197 최소 스패닝 트리 with Python"
date: "2026-12-18 11:46:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1197" target="_blank">BOJ 1197 최소 스패닝 트리</a>

<br>

### 💡 조건

1.  정점의 개수 **V** (1 ≤ V ≤ 10,000)와 간선의 개수 **E** (1 ≤ E ≤ 100,000)가 주어진다.

2.  각 간선 `A, B, C` 는 두 정점을 잇는 가중치 **C** (음수 가능, |C| ≤ 1,000,000)를 나타낸다.

3.  모든 정점을 연결하는 **최소 스패닝 트리(MST)의 가중치 합**을 출력한다.

4.  **최소 스패닝 트리, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
1 2 1
2 3 2
1 3 3
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  간선 목록 `edges` 에 `(c, a, b)` 형태로 모든 간선을 모은 뒤 `edges.sort()` 로 가중치 오름차순 정렬한다.

2.  유니온 파인드에서 `find(x)` 는 재귀 대신 반복문으로 경로 절반 압축(`parent[x] = parent[parent[x]]`)을 수행하고, `union(a, b)` 는 `size` 배열을 이용해 작은 트리를 큰 트리 밑에 붙인다.

    ```py
    def union(a, b):
        a = find(a)
        b = find(b)
        if a == b:
            return False
        if size[a] < size[b]:
            a, b = b, a
        parent[b] = a
        size[a] += size[b]
        return True
    ```

3.  정렬된 간선을 순회하며 `union(a, b)` 가 성공할 때마다 `answer += c`, `count += 1` 을 갱신하고, 간선이 `V - 1` 개 선택되면 즉시 종료한 뒤 `answer` 를 출력한다.

<br>

### 🖥 소스 코드

```py
import sys

input = sys.stdin.readline

V, E = map(int, input().split())

parent = list(range(V + 1))
size = [1] * (V + 1)

edges = []

for _ in range(E):
    a, b, c = map(int, input().split())
    edges.append((c, a, b))

edges.sort()


def find(x):
    while parent[x] != x:
        parent[x] = parent[parent[x]]
        x = parent[x]

    return x


def union(a, b):
    a = find(a)
    b = find(b)

    if a == b:
        return False

    if size[a] < size[b]:
        a, b = b, a

    parent[b] = a
    size[a] += size[b]

    return True


answer = 0
count = 0

for c, a, b in edges:
    if union(a, b):
        answer += c
        count += 1

        if count == V - 1:
            break

print(answer)
```

<br>

### 💾 느낀점

크러스컬 알고리즘의 기본형 문제라 경로 압축과 union-by-size를 반복문으로 깔끔하게 구현해 두었다.
간선 수가 V - 1에 도달하면 바로 반복을 끊어 불필요한 탐색을 줄였다.
