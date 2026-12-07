---
author: ["Jxun-h"]
title: "[BOJ] 14567 선수과목 (Prerequisite) with Python"
date: "2026-12-07 05:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "위상 정렬", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14567" target="_blank">BOJ 14567 선수과목 (Prerequisite)</a>

<br>

### 💡 조건

1.  어떤 과목들은 **선수과목**이 있어, 해당되는 모든 과목을 먼저 이수해야 들을 수 있다.

2.  계산을 간소화하기 위해 아래 조건을 둔다.
    -   한 학기에 들을 수 있는 **과목 수에는 제한이 없다**
    -   모든 과목은 **매 학기 항상 개설**된다

3.  모든 과목에 대해 **각 과목을 이수하려면 최소 몇 학기가 걸리는지** 구하는 문제.

4.  과목 수 N은 1 이상 1000 이하, 선수 조건 수 M은 0 이상 500000 이하이다.  
    `A < B` 인 입력만 주어진다.

5.  **위상 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
3 2
2 3
1 2
```

#### 실행결과

```py
1 2 3
```

<br>

### ⌨️ 문제 풀이

1.  한 학기에 들을 수 있는 과목 수에 제한이 없으므로,  
    어떤 과목의 이수 학기는 **선수과목들이 모두 끝난 바로 다음 학기**가 된다.

2.  이건 **위상 정렬**로 앞에서부터 차례로 풀어나가면 된다.  
    각 과목마다 **아직 안 들은 선수과목의 수**를 `indegree` 로 센다.

3.  선수과목이 하나도 없는 과목은 **1학기에 들을 수 있으므로** 큐에 넣고 시작한다.

    ```py
    if indegree[i] == 0:
        q.append((i, 1))
    ```

4.  큐에서 과목을 하나 꺼내면, 그 과목을 선수로 하는 과목들의 `indegree` 를 하나씩 줄인다.  
    **0이 되면 더 이상 기다릴 선수과목이 없으므로** 그 다음 학기에 들을 수 있다.

    ```py
    indegree[i] -= 1
    if indegree[i] == 0:
        q.append((i, sem + 1))
    ```

5.  큐에 **학기 번호를 같이 넣어 다니면** 따로 계산할 필요가 없다.  
    꺼낸 과목의 학기에 1을 더한 값이 그 다음 과목의 학기다.

6.  선수과목이 없는 과목은 1학기이므로, 답 딕셔너리를 **전부 1로 초기화**해 두었다.

7.  마지막에 1번 과목부터 N번 과목까지 순서대로 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n, m = map(int, stdin.readline().split())
indegree = [0 for _ in range(n + 1)]
graph = [[] for _ in range(n + 1)]

for _ in range(m):
    a, b = map(int, stdin.readline().split())
    graph[a].append(b)
    indegree[b] += 1

q = deque()
answer = {x: 1 for x in range(1, n + 1)}

for i in range(1, n + 1):
    if indegree[i] == 0:
        q.append((i, 1))
        answer[i] = 1

while q:
    now, sem = q.popleft()

    for i in graph[now]:
        indegree[i] -= 1
        if indegree[i] == 0:
            q.append((i, sem + 1))
            answer[i] = sem + 1

print(*answer.values())
```

<br>

### 💾 느낀점

1.  **"한 학기에 들을 수 있는 과목 수에 제한이 없다"** 가 핵심 조건이었다.  
    제한이 있었다면 훨씬 어려운 문제가 됐을 것이다.

2.  큐에 값만 넣지 않고 **학기 번호를 같이 넣는 방식**이 깔끔했다.  
    별도의 배열을 두지 않아도 되고 코드도 짧아진다.

3.  [2056번 작업](/posts/problem-solving/boj-2056-%EC%9E%91%EC%97%85-with-python/)은 번호 순서가 보장되어 위상 정렬을 생략할 수 있었는데,  
    이 문제도 `A < B` 조건이 있어서 사실 순서대로 훑어도 되지만 위상 정렬이 더 직관적이었다.
