---
author: ["Jxun-h"]
title: "[BOJ] 1326 폴짝폴짝 with Python"
date: "2026-12-07 16:15:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1326" target="_blank">BOJ 1326 폴짝폴짝</a>

<br>

### 💡 조건

1.  개구리가 일렬로 놓여 있는 징검다리 사이를 뛰어다니고 있다.

2.  징검다리에는 숫자가 각각 쓰여 있는데, 어떤 징검다리에서 점프할 때는 **그 징검다리에 쓰여 있는 수의 배수만큼 떨어져 있는 곳으로만** 갈 수 있다.

3.  개구리가 a번째 징검다리에서 b번째 징검다리까지 **최소 몇 번 점프**해서 갈 수 있는지 구한다.

4.  첫째 줄에 징검다리의 개수 N(1 ≤ N ≤ 10,000)이 주어지고, 이어서 각 징검다리에 쓰여 있는 N개의 정수가 주어진다.

5.  그 다음 줄에는 N보다 작거나 같은 자연수 a, b가 주어진다. 징검다리에 쓰여 있는 정수는 10,000보다 작거나 같은 자연수이다.

6.  a에서 b로 갈 수 없는 경우에는 **-1** 을 출력한다.

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 2 2 1 2
1 5
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
6
3 3 3 3 3 3
1 6
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  "배수만큼 떨어진 칸으로 이동"을 **간선**으로 보면 그냥 최단 거리 문제다.  
    간선 가중치가 전부 1이니 BFS 로 충분하다.

2.  간선을 미리 만들어 두지 않고 **큐에서 꺼낼 때마다 그 자리에서 계산**한다.  
    `bridge[node]` 만큼씩 건너뛰면 되므로 `range` 두 개로 끝난다.

    ```py
    for n in range(node, N, bridge[node]):
    for n in range(node, -1, -bridge[node]):
    ```

3.  오른쪽 방향과 왼쪽 방향을 따로 돌아야 한다. 음수 step 을 쓰는 두 번째 `range` 가 왼쪽이다.

4.  `check` 는 방문 여부와 점프 횟수를 같이 담는다. `-1` 이면 아직 안 간 곳이다.  
    시작 칸만 0으로 두고 시작한다.

5.  방문하지 않은 칸을 만나면 `check[n] = check[node] + 1` 로 적고 큐에 넣는다.  
    BFS 라 처음 적히는 값이 곧 최솟값이다.

6.  목적지 `b - 1` 에 값을 적는 순간 바로 돌려준다. 더 돌 이유가 없다.

7.  `range` 의 시작을 `node` 로 두었기 때문에 자기 자신도 후보에 들어가지만, `check[node]` 가 이미 -1 이 아니라 그냥 지나간다.

8.  큐가 비도록 목적지를 못 만났으면 갈 수 없는 경우라 -1 을 돌려준다.  
    배수가 전부 커서 특정 칸에 영영 못 닿는 경우가 여기 해당한다.

9.  칸마다 `range` 를 도는 비용은 `N / bridge[node]` 라서 전부 1이어도 N이 10,000이면 충분히 빠르다.

<br>

### 🖥 소스 코드

```py
from collections import deque


def bfs(a, b, bridge, N):
    q = deque()
    q.append(a - 1)
    check = [-1] * N
    check[a - 1] = 0
    while q:
        node = q.popleft()
        for n in range(node, N, bridge[node]):
            if check[n] == -1:
                q.append(n)
                check[n] = check[node] + 1
                if n == b - 1:
                    return check[n]
        for n in range(node, -1, -bridge[node]):
            if check[n] == -1:
                q.append(n)
                check[n] = check[node] + 1
                if n == b - 1:
                    return check[n]
    return -1


N = int(input())
bridge = list(map(int, input().split()))
a, b = map(int, input().split())
print(bfs(a, b, bridge, N))
```

<br>

### 💾 느낀점

1.  간선을 미리 만들지 않고 **필요할 때 그 자리에서 뽑아 쓰는** 방식이 인상 깊었다.  
    N이 10,000인데 전부 1이면 간선이 5천만 개라 미리 만들었으면 메모리부터 터졌을 것이다.

2.  뒤로도 갈 수 있다는 걸 문제에서 따로 강조하지 않아 왼쪽 방향을 빼먹기 쉽다.  
    "배수만큼 떨어져 있는 곳"이라는 표현에 양쪽이 다 들어 있다는 걸 늦게 알아챘다.

3.  `range(node, -1, -bridge[node])` 처럼 음수 step 을 쓰는 건 자주 쓰지 않아서 매번 헷갈린다.  
    끝값을 -1로 둬야 0번 칸까지 포함된다는 걸 다시 확인했다.

4.  목적지에 값을 적는 순간 바로 반환하도록 해서 불필요한 탐색을 줄였다.  
    큐가 빌 때까지 돌려도 답은 같지만, 이쪽이 끝나는 지점이 분명해서 마음에 들었다.
