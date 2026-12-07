---
author: ["Jxun-h"]
title: "[BOJ] 2468 안전 영역 with Python"
date: "2026-12-07 17:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2468" target="_blank">BOJ 2468 안전 영역</a>

<br>

### 💡 조건

1.  어떤 지역의 높이 정보가 2차원 배열로 주어진다. 장마철에 물에 잠기는 지역을 피해 안전한 영역을 알아보려 한다.

2.  물에 잠기지 않는 **안전한 영역**이란 물에 잠기지 않는 지점들이 **서로 인접해 있으며 그 크기가 최대인** 영역을 말한다.

3.  이때 **물에 잠기는 높이를 바꿔 가며** 안전한 영역의 개수를 세어 **그 최댓값**을 구한다.

4.  첫째 줄에 배열의 행과 열의 개수 N이 입력된다. N은 **2 이상 100 이하**의 정수이다.

5.  둘째 줄부터 N개의 줄에 높이 정보가 빈 칸을 사이에 두고 입력된다. 높이는 **1 이상 100 이하**의 정수이다.

6.  첫째 줄에 **물에 잠기지 않는 안전한 영역의 최대 개수**를 출력한다.

7.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
6 8 2 6 2
3 2 3 4 6
6 7 3 3 2
7 2 5 3 6
8 9 5 2 7
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
7
9 9 9 9 9 9 9
9 2 1 2 1 2 9
9 1 8 7 8 1 9
9 2 7 9 7 2 9
9 1 8 7 8 1 9
9 2 1 2 1 2 9
9 9 9 9 9 9 9
```

#### 실행결과 2

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  **물 높이를 하나 정하면** 그 높이보다 높은 칸들이 몇 덩어리인지 세는 문제가 된다.  
    그러니 물 높이를 바꿔 가면서 연결 요소 개수를 세고 최댓값을 가져오면 된다.

2.  물 높이 후보는 **지역에 실제로 등장하는 높이뿐**이다.  
    그 사이의 값을 넣어도 잠기는 칸이 똑같기 때문이다.

    ```py
    rain = list(set(rain))
    ```

3.  입력을 받으면서 `arr` 에 2차원으로 쌓고, 동시에 `rain` 에 전부 펼쳐 담는다.  
    나중에 `set` 으로 중복만 걷어 내면 후보 목록이 된다.

4.  높이 후보 하나마다 **원본을 건드리면 안 되므로** `deepcopy` 로 복사본을 만든다.  
    DFS 가 방문한 칸을 0으로 지워 버리기 때문이다.

5.  `dfs(x, y, graph, v)` 는 `graph[x][y] > v` 인 칸, 즉 **물에 안 잠기는 칸**만 타고 퍼진다.  
    방문한 칸은 0으로 바꿔 두면 다시 들어오지 않는다.

6.  1이었던 영역에서 시작했을 때만 `True` 를 돌려주므로, 바깥 이중 반복에서 `result` 를 세면 그 높이에서의 안전 영역 개수가 된다.

7.  `m` 은 1로 시작한다. **비가 아예 안 올 수도 있고** 그때는 전체가 한 덩어리라 답이 최소 1이기 때문이다.

    ```py
    if result > m:
        m = result
    ```

8.  높이가 1~100 이라 후보가 최대 100개, 각 후보마다 100 × 100 을 훑으니 100만 번 정도다.  
    복사 비용까지 더해도 돌아간다.

9.  한 덩어리가 아주 커질 수 있어서 `setrecursionlimit(10000)` 으로 재귀 한도를 올려 두었다.

<br>

### 🖥 소스 코드

```py
import sys
from copy import deepcopy
sys.setrecursionlimit(10000)

n = int(sys.stdin.readline().rstrip())
arr = []
rain = []
m = 1


def dfs(x, y, graph, v):
    if x < 0 or y < 0 or x >= n or y >= n:
        return False

    if graph[x][y] > v:
        graph[x][y] = 0
        dfs(x - 1, y, graph, v)
        dfs(x, y - 1, graph, v)
        dfs(x + 1, y, graph, v)
        dfs(x, y + 1, graph, v)

        return True

    return False


for step in range(n):
    tmp = list(map(int, sys.stdin.readline().rstrip().split()))
    arr.append(tmp)
    rain.extend(tmp)

rain = list(set(rain))

for v in rain:
    result = 0
    graph = deepcopy(arr)

    for x in range(n):
        for y in range(n):
            if dfs(x, y, graph, v):
                result += 1

    if result > m:
        m = result

print(m)
```

<br>

### 💾 느낀점

1.  **물 높이 후보를 등장한 높이로만 좁히는** 게 이 문제의 첫 관문이었다.  
    1부터 100까지 전부 돌려도 되지만, 왜 그래도 되는지 설명할 수 있는 게 더 중요했다.

2.  비가 안 오는 경우를 따로 챙겨야 한다는 걸 늦게 알았다.  
    `m` 을 0이 아니라 1로 시작하는 한 글자 차이로 해결됐다.

3.  높이마다 지도를 통째로 복사하는 게 낭비 같았는데, 방문 배열을 따로 두는 것과 결국 비슷한 비용이라 그냥 뒀다.  
    `deepcopy` 가 느리다는 얘기를 들어서 조금 걱정했지만 100번 정도는 괜찮았다.

4.  연결 요소 세기 자체는 똑같은데 **조건 하나가 바뀌면서 전부 다시 세어야 한다**는 구조가 재미있었다.
