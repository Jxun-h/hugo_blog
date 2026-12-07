---
author: ["Jxun-h"]
title: "[BOJ] 17471 게리맨더링 with Python"
date: "2026-12-07 18:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17471" target="_blank">BOJ 17471 게리맨더링</a>

<br>

### 💡 조건

1.  백준시는 N개의 구역으로 나누어져 있고, 구역은 1번부터 N번까지 번호가 매겨져 있다.

2.  구역을 **두 개의 선거구**로 나눠야 하고, 각 구역은 두 선거구 중 하나에 포함되어야 한다.

3.  선거구는 **구역을 적어도 하나 포함**해야 하고, 한 선거구에 포함되어 있는 구역은 **모두 연결**되어 있어야 한다.

4.  첫째 줄에 구역의 개수 N이 주어진다. (2 ≤ N ≤ 10)

5.  둘째 줄에 구역의 인구가 1번 구역부터 순서대로 주어진다. (1 ≤ 인구 ≤ 100)

6.  셋째 줄부터 N개의 줄에 각 구역과 인접한 구역의 수와 번호가 주어진다.

7.  두 선거구의 **인구 차이의 최솟값**을 출력하고, 나눌 수 없으면 **-1** 을 출력한다.

8.  **BFS, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
5 2 3 4 1 2
2 2 4
4 1 3 6 5
2 4 2
2 1 3
1 2
1 2
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
6
1 1 1 1 1 1
2 2 4
4 1 3 6 5
2 4 2
2 1 3
1 2
1 2
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  N이 **10 이하**라 모든 나누기를 다 해 봐도 된다.  
    부분집합이 1,024개뿐이고, 그중 절반만 보면 충분하다.

2.  그래서 `itertools.combinations` 로 **크기 1부터 N//2 까지의 조합**을 전부 만든다.  
    나머지는 자동으로 반대편 선거구가 되므로 절반만 봐도 모든 분할을 덮는다.

    ```py
    for i in range(1, n//2 + 1):
        combis = list(itertools.combinations(range(n), i))
    ```

3.  `bfs(same)` 는 주어진 구역 묶음 안에서만 이동하면서 **인구 합과 방문한 구역 수**를 돌려준다.

    ```py
    for u in g[v]:
        if u not in visited and u in same:
    ```

4.  `u in same` 조건이 "같은 선거구 안에서만 이동"을 표현한다.

5.  두 묶음 각각에 BFS 를 돌리고 **방문한 구역 수의 합이 N이면** 둘 다 연결되어 있다는 뜻이다.  
    하나라도 끊겨 있으면 합이 N보다 작아진다.

    ```py
    if v1 + v2 == n:
        result = min(result, abs(sum1 - sum2))
    ```

6.  연결 여부를 따로 검사하지 않고 **BFS 가 센 개수로 판정**하는 게 깔끔했다.

7.  끝까지 한 번도 유효한 분할을 못 찾으면 `result` 가 `inf` 그대로라 -1 을 출력한다.

8.  조합이 500개 남짓이고 각 조합마다 BFS 두 번이라 전부 돌려도 금방이다.

<br>

### 🖥 소스 코드

```py
import sys, itertools, collections

def bfs(same):
    start = same[0]
    q = collections.deque([start])
    visited = set([start])
    _sum = 0
    while q:
        v = q.popleft()
        _sum += pp[v]
        for u in g[v]:
            if u not in visited and u in same:
                q.append(u)
                visited.add(u)
    return _sum, len(visited)

n = int(sys.stdin.readline().strip())
pp = [int(x) for x in sys.stdin.readline().split()]
g = collections.defaultdict(list)
result = float('inf')

for i in range(n):
    _input = [int(x) for x in sys.stdin.readline().split()]
    for j in range(1, _input[0]+1):
        g[i].append(_input[j]-1)

for i in range(1, n//2 + 1):
    combis = list(itertools.combinations(range(n), i))
    for combi in combis:
        sum1, v1 = bfs(combi)
        sum2, v2 = bfs([i for i in range(n) if i not in combi])
        if v1 + v2 == n: #2번의 bfs를 통해 모든 노드가 방문되었는지 확인한다.
            result = min(result, abs(sum1 - sum2))

if result != float('inf'):
    print(result)
else:
    print(-1)
```

<br>

### 💾 느낀점

1.  **N이 작으면 전부 해 보는 게 정답**인 전형적인 문제였다.  
    10이라는 숫자를 보는 순간 조합을 떠올려야 했다.

2.  연결 여부를 BFS 가 센 개수로 판정하는 아이디어가 마음에 들었다.  
    따로 검사 함수를 만들 필요가 없었다.

3.  크기를 N//2 까지만 도는 이유를 설명하려니 한 번 멈칫했다.  
    **[A, B] 와 [B, A] 는 같은 분할**이라 절반만 보면 된다.

4.  `u in same` 이 리스트 탐색이라 느릴 수 있는데, N이 10이라 신경 쓰지 않았다.  
    집합으로 바꿨으면 더 깔끔했을 것 같다.
