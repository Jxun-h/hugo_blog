---
author: ["Jxun-h"]
title: "[BOJ] 13905 세부 with Python"
date: "2026-12-15 22:22:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13905" target="_blank">BOJ 13905 세부</a>

<br>

### 💡 조건

1.  집과 다리로 이루어진 섬에서, 다리마다 **무게 제한**이 있다.

2.  출발점에서 도착점까지 갈 때 **들고 갈 수 있는 최대 무게**를 구한다.

3.  집은 100,000개, 다리는 300,000개 이하다.

4.  **이분 탐색, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 9
1 5
1 2 2
1 7 4
2 3 5
3 7 5
4 6 1
6 7 4
5 6 3
5 7 1
3 5 2
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  "들고 갈 수 있는 무게 x"는 **x 이상인 다리만 써서 도착할 수 있는가**로 바꿀 수 있다.

2.  x가 작을수록 쓸 수 있는 다리가 많아지므로 **단조롭다.** 그래서 **이분 탐색**이 통한다.

3.  후보 x마다 **그 이상인 다리만 남긴 그래프에서 BFS**로 도달 가능한지 본다.

    ```py
    def solve(mid):
        ...
    ```

4.  도달할 수 있으면 더 큰 값을, 못 하면 더 작은 값을 시도한다.

5.  답의 범위가 1부터 1,000,000이므로 **20번 정도**만 확인하면 된다.

6.  최대 스패닝 트리를 만들어 경로의 최솟값을 보는 방법으로도 풀 수 있다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, m = map(int, stdin.readline().split())
s, e = map(int, stdin.readline().split())
answer = 0

arr = [[] for _ in range(n + 1)]

for i in range(m):
    h1, h2, k = map(int, stdin.readline().split())
    arr[h1].append((k, h2))
    arr[h2].append((k, h1))


def solve(mid):
    q = deque()
    q.append(s)
    visited = [1 for _ in range(n + 1)]
    visited[s] = 0

    while q:
        now = q.popleft()

        if now == e:
            return True

        for c, node in arr[now]:
            if visited[node] and mid <= c:
                q.append(node)
                visited[node] = 0

    return False


l, r = 1, 1000000

while l <= r:
    mid = (l + r) // 2
    if solve(mid):
        l = mid + 1
        answer = mid
    else:
        r = mid - 1

print(answer)
```

<br>

### 💾 느낀점

"최솟값을 최대로"라는 형태가 나오면 이분 탐색을 떠올리게 되는데, 이 문제가 그 전형이었다.
판정 함수가 BFS 한 번이라는 점에서, 탐색과 그래프가 자연스럽게 묶이는 구조였다.
