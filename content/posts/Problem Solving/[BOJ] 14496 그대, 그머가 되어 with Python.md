---
author: ["Jxun-h"]
title: "[BOJ] 14496 그대, 그머가 되어 with Python"
date: "2026-12-07 18:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14496" target="_blank">BOJ 14496 그대, 그머가 되어</a>

<br>

### 💡 조건

1.  야민정음이란 **비슷한 모양의 글자를 원래 문자 대신에 사용하는 것**을 일컫는다.  
    아무 문자나 치환할 수 있는 건 아니며 치환이 가능한 몇 개의 문자들이 정해져 있다.

2.  머호는 문자 **a를 문자 b로** 바꾸려 하고, N개의 문자와 치환 가능한 문자쌍 M개가 있다.

3.  a를 b로 바꾸기 위한 **치환의 최소 횟수**를 구한다.

4.  첫째 줄에 바꾸려 하는 문자 a와 b가 주어진다.

5.  둘째 줄에 전체 문자의 수 N과 치환 가능한 문자쌍의 수 M이 주어진다. (1 ≤ N ≤ 1,000, 1 ≤ M ≤ 10,000)

6.  이후 M개의 줄에 걸쳐 치환 가능한 문자쌍이 주어진다. 모든 문자는 N 이하의 자연수로 표현된다.

7.  치환이 **불가능한 경우는 -1** 을 출력한다.

8.  **BFS, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
4 4
1 3
1 4
3 2
4 2
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  문제 설명은 길지만 **문자를 정점, 치환 가능한 쌍을 간선**으로 보면 그냥 최단 거리 문제다.

2.  치환은 양방향이므로 간선을 양쪽에 모두 넣는다.

    ```py
    graph[i].append(j)
    graph[j].append(i)
    ```

3.  간선 비용이 전부 1이라 BFS 한 번이면 끝난다.

4.  큐에는 `(지금 문자, 지금까지 치환한 횟수)` 를 같이 넣어 비용을 들고 다닌다.

5.  꺼낸 문자가 `end` 면 그때의 `cost` 가 답이다. 꺼내는 시점에 검사하므로 최솟값이 보장된다.

6.  이웃을 큐에 **넣는 순간** `visited` 를 켠다. 간선이 1만 개라 같은 문자가 여러 번 들어올 수 있다.

7.  큐가 다 비도록 `end` 를 못 만나면 두 문자가 이어져 있지 않다는 뜻이라 -1 을 돌려준다.

8.  a와 b가 같으면 처음 꺼낼 때 바로 0이 나온다.

9.  정점이 1,000개 간선이 1만 개라 한 번 훑는 데 부담이 없다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

a, b = map(int, stdin.readline().split())
n, m = map(int, stdin.readline().split())

graph = [[] for _ in range(n + 1)]
for _ in range(m):
    i, j = map(int, stdin.readline().split())
    graph[i].append(j)
    graph[j].append(i)


def bfs(start, end):
    q = deque()
    visited = [0 for _ in range(n + 1)]
    q.append((start, 0))

    while q:
        now, cost = q.popleft()

        if now == end:
            return cost

        for node in graph[now]:
            if not visited[node]:
                q.append((node, cost + 1))
                visited[node] = 1

    return -1


print(bfs(a, b))
```

<br>

### 💾 느낀점

1.  문제 지문이 야민정음 이야기로 길게 쓰여 있어서 처음엔 뭘 구하라는 건지 헷갈렸다.  
    **"문자 = 정점, 치환쌍 = 간선"** 으로 바꿔 읽는 순간 평범한 BFS 가 됐다.

2.  이런 식으로 포장이 두꺼운 문제는 **먼저 무엇이 정점이고 무엇이 간선인지**부터 적어 보는 게 빠른 것 같다.

3.  치환이 양방향이라는 건 지문에 직접 적혀 있지 않다.  
    예시로 든 a-b-d, a-c-d 를 보고 유추했다.

4.  불가능한 경우 -1 을 돌려주는 처리를 `while` 밖에 두는 건 이제 손에 붙었다.
