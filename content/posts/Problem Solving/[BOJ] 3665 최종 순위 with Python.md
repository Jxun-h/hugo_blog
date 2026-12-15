---
author: ["Jxun-h"]
title: "[BOJ] 3665 최종 순위 with Python"
date: "2026-12-15 22:03:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "위상 정렬", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3665" target="_blank">BOJ 3665 최종 순위</a>

<br>

### 💡 조건

1.  **작년 순위**와, 작년에 비해 **상대적 순위가 바뀐 팀 쌍**이 주어진다.

2.  **올해 순위**를 만들어 출력한다.

3.  순위를 확정할 수 없으면 **`?`**, 모순이면 **`IMPOSSIBLE`** 을 출력한다.

4.  **위상 정렬, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
5
5 4 3 2 1
2
2 4
3 4
3
2 3 1
0
4
1 2 3 4
3
1 2
3 4
2 3
```

#### 실행결과 1

```py
5 3 2 4 1 
2 3 1 
IMPOSSIBLE
```

<br>

### ⌨️ 문제 풀이

1.  작년 순위는 **모든 쌍의 앞뒤 관계**를 알려 주므로, 그대로 방향 간선으로 둔다.

    ```py
    arr[data[i - 1]][data[j - 1]] = True
    indegree[data[j - 1]] += 1
    ```

2.  바뀐 쌍은 **간선의 방향을 뒤집고** 진입 차수를 함께 고친다.

3.  그다음 **위상 정렬**로 순서를 만든다.

4.  판정이 두 가지 더 있다.
    - 진입 차수가 0인 팀이 **한 번에 두 개 이상** 나오면 순서를 정할 수 없으므로 `?`
    - 끝까지 정렬하지 못하면(사이클) `IMPOSSIBLE`

5.  이 두 조건이 위상 정렬 과정에서 자연히 드러난다는 점이 이 문제의 설계다.

6.  팀 수가 많지 않아 인접 행렬로 관계를 들고 있어도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque


def solution():
    n = int(stdin.readline())
    data = list(map(int, stdin.readline().split()))

    arr = [[False] * (n + 1) for _ in range(n + 1)]
    indegree = [0] * (n + 1)

    for i in range(1, n + 1):
        for j in range(i + 1, n + 1):
            arr[data[i - 1]][data[j - 1]] = True
            indegree[data[j - 1]] += 1

    for _ in range(int(stdin.readline())):
        a, b = map(int, stdin.readline().split())

        if arr[a][b]:
            arr[a][b] = False
            arr[b][a] = True
            indegree[b] -= 1
            indegree[a] += 1
        else:
            arr[a][b] = True
            arr[b][a] = False
            indegree[b] += 1
            indegree[a] -= 1

    cy, res, cer = False, [], True
    q = deque()

    for i in range(1, n + 1):
        if indegree[i] == 0:
            q.append(i)
            
    for _ in range(n):
        if len(q) == 0:
            cy = True
            break

        if len(q) >= 2:
            cer = False

        now = q.popleft()
        res.append(now)

        for j in range(1, n + 1):
            if arr[now][j]:
                indegree[j] -= 1
                if indegree[j] == 0:
                    q.append(j)

    if cy:
        print("IMPOSSIBLE")

    elif not cer:
        print("?")

    else:
        for i in res:
            print(i, end=' ')
        print()


for _ in range(int(stdin.readline())):
    solution()
```

<br>

### 💾 느낀점

"상대적 순위"를 모든 쌍의 간선으로 바꾸는 순간 익숙한 위상 정렬 문제가 됐다.
답이 하나로 정해지지 않는 경우와 모순인 경우를 같은 과정에서 가려낼 수 있다는 점이 재미있었다.
