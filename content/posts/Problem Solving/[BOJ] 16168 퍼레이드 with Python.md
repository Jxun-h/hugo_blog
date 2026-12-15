---
author: ["Jxun-h"]
title: "[BOJ] 16168 퍼레이드 with Python"
date: "2026-12-15 22:30:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그래프 이론", "오일러 경로", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16168" target="_blank">BOJ 16168 퍼레이드</a>

<br>

### 💡 조건

1.  지점과 연결 구간으로 이루어진 경로에서, **모든 구간을 정확히 한 번씩** 지날 수 있는지 판정한다.

2.  같은 지점은 여러 번 지나도 된다.

3.  가능하면 `YES`, 아니면 `NO` 를 출력한다.

4.  **그래프, 오일러 경로 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 5
1 2
1 3
1 4
2 3
2 4
```

#### 실행결과 1

```py
YES
```

#### 예제 2

```py
5 8
1 2
1 3
1 4
1 5
2 3
2 4
3 5
4 5
```

#### 실행결과 2

```py
NO
```

<br>

### ⌨️ 문제 풀이

1.  모든 간선을 한 번씩 지나는 경로는 **오일러 경로**다.

2.  오일러 경로가 있으려면 두 조건이 필요하다.
    - 간선이 있는 정점들이 **모두 하나로 연결**돼 있어야 한다.
    - **차수가 홀수인 정점이 0개 또는 2개**여야 한다.

3.  연결 여부는 **유니온 파인드**로 확인했다.

4.  차수는 입력을 읽으면서 세어 둔다.

5.  홀수 차수가 2개면 그 두 점이 시작과 끝이 되고, 0개면 어디서 시작해도 제자리로 돌아온다.

6.  두 조건 중 하나만 봐도 안 되고, 둘 다 확인해야 한다.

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

    if level[a] >= level[b]:
        parent[b] = a
        if level[a] == level[b]:
            level[a] += 1

    else:
        parent[a] = b


v, e = map(int, stdin.readline().split())
graph = [[] * (v + 1) for _ in range(v + 1)]
level = [0 for _ in range(v + 1)]
parent = [x for x in range(v + 1)]

for _ in range(e):
    a, b = map(int, stdin.readline().split())

    if find_parent(parent, a) != find_parent(parent, b):
        union_parent(parent, a, b)

    if a > b:
        a, b = b, a

    graph[a].append(b)
    graph[b].append(a)

pivot = find_parent(parent, 1)

for i in range(2, v + 1):
    if pivot != find_parent(parent, i):
        print('NO')
        exit()

cnt = 0
for s in range(1, v + 1):
    if len(graph[s]) & 1:
        cnt += 1

print('YES' if cnt == 2 or not cnt else 'NO')
```

<br>

### 💾 느낀점

오일러 경로의 조건을 외우고 있느냐로 갈리는 문제라, 조건을 다시 정리하기 좋았다.
연결성과 차수 두 가지를 모두 봐야 한다는 점이 빠뜨리기 쉬운 부분이었다.
