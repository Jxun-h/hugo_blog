---
author: ["Jxun-h"]
title: "[BOJ] 1922 네트워크 연결 with Python"
date: "2026-12-15 21:38:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "최소 스패닝 트리", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1922" target="_blank">BOJ 1922 네트워크 연결</a>

<br>

### 💡 조건

1.  컴퓨터 N개를 연결하는 비용이 주어진다.

2.  **모든 컴퓨터가 연결되도록** 하는 최소 비용을 출력한다.

3.  **최소 스패닝 트리, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
9
1 2 5
1 3 4
2 3 2
2 4 7
3 4 6
3 5 11
4 5 3
4 6 8
5 6 8
```

#### 실행결과 1

```py
23
```

<br>

### ⌨️ 문제 풀이

1.  전형적인 **최소 스패닝 트리** 문제다. **크러스컬**로 풀었다.

2.  간선을 **비용 순으로 정렬**한 뒤 싼 것부터 본다.

    ```py
    edges.sort(key= lambda x: x[2])
    ```

3.  두 끝이 이미 같은 집합이면 **사이클**이 생기므로 건너뛴다.

4.  아니면 합치고 비용을 더한다. 합칠 때는 번호가 작은 쪽을 대표로 삼았다.

5.  대표를 찾을 때 **경로 압축**을 넣어 다음 탐색을 빠르게 했다.

6.  간선을 N-1개 고르면 끝나므로, 그 시점에 멈추면 더 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
m = int(stdin.readline())
parent = [x for x in range(n + 1)]
edges = []

for _ in range(m):
    edges.append(list(map(int, stdin.readline().split())))

edges.sort(key= lambda x: x[2])


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


answer = 0
for a, b, c in edges:
    aroot = find_parent(parent, a)
    broot = find_parent(parent, b)

    if aroot != broot:
        if aroot > broot:
            parent[aroot] = broot

        else:
            parent[broot] = aroot

        answer += c

print(answer)
```

<br>

### 💾 느낀점

크러스컬의 기본 형태를 묻는 문제라, 정렬과 유니온 파인드만 정확히 쓰면 끝났다.
1647(도시 분할 계획)과 같은 틀인데 그쪽은 마지막 간선을 빼는 한 줄이 더 붙는다.
