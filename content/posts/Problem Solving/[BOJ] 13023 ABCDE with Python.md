---
author: ["Jxun-h"]
title: "[BOJ] 13023 ABCDE with Python"
date: "2026-12-08 08:48:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "백트래킹", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13023" target="_blank">BOJ 13023 ABCDE</a>

<br>

### 💡 조건

1.  BOJ 알고리즘 캠프에는 총 N명이 참가하고 있다. 사람들은 **0번부터 N-1번**으로 번호가 매겨져 있고 일부 사람들은 친구이다.

2.  다음과 같은 친구 관계를 가진 사람 **A, B, C, D, E** 가 존재하는지 구한다.

3.  A는 B와, B는 C와, C는 D와, D는 E와 친구다.  
    즉 **길이 4짜리 경로(정점 5개)** 가 있는지 묻는 것이다.

4.  첫째 줄에 사람의 수 N (5 ≤ N ≤ 2000)과 친구 관계의 수 M (1 ≤ M ≤ 2000)이 주어진다.

5.  둘째 줄부터 M개의 줄에 정수 a와 b가 주어지며 a와 b가 친구라는 뜻이다. (0 ≤ a, b ≤ N-1, a ≠ b)

6.  조건에 맞는 A, B, C, D, E가 존재하면 **1**, 없으면 **0** 을 출력한다.

7.  **DFS, 백트래킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 4
0 1
1 2
2 3
3 4
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
5 5
0 1
1 2
2 3
3 0
1 4
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
6 5
0 1
0 2
0 3
0 4
0 5
```

#### 실행결과 3

```py
0
```

#### 예제 4

```py
8 8
1 7
3 7
4 7
3 4
4 6
3 5
0 4
2 7
```

#### 실행결과 4

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  **다섯 명이 한 줄로 이어지는 경로**를 찾는 문제다. 모두 서로 다른 사람이어야 한다.

2.  정점이 2,000개지만 **깊이가 4로 고정**되어 있어서 그냥 다 뻗어 봐도 된다.

3.  `solve(start, cnt)` 는 지금 사람과 **지금까지 이어진 깊이**를 들고 다닌다.  
    들어오자마자 방문 표시를 한다.

    ```py
    visited[start] = True
    if cnt > 3:
        print(1)
        exit()
    ```

4.  `cnt` 가 4가 되는 순간이 다섯 명이 이어진 시점이다. 그때 1을 출력하고 **바로 프로그램을 끝낸다.**  
    하나만 찾으면 되므로 더 돌 이유가 없다.

5.  아직 안 간 친구로 내려가고, **돌아오면 방문 표시를 지운다.**

    ```py
    for i in arr[start]:
        if not visited[i]:
            solve(i, cnt + 1)
            visited[i] = False
    ```

6.  지우는 줄이 없으면 한 경로만 보고 끝나서 다른 경로를 못 찾는다. 전형적인 백트래킹이다.

7.  출발점을 0번부터 N-1번까지 모두 바꿔 가며 돌린다.  
    매번 `visited` 를 새로 만들어 앞 탐색의 흔적을 지운다.

8.  끝까지 못 찾았으면 반복이 모두 끝난 뒤 0을 출력한다.

9.  간선이 2,000개뿐이라 깊이 4짜리 경로의 수가 많지 않다. 전부 뻗어도 금방 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6
                  )
n, m = map(int, stdin.readline().split())
arr = [[] for _ in range(n)]
for _ in range(m):
    a, b = map(int, stdin.readline().split())
    arr[a].append(b)
    arr[b].append(a)


def solve(start, cnt):
    visited[start] = True

    if cnt > 3:
        print(1)
        exit()

    for i in arr[start]:
        if not visited[i]:
            solve(i, cnt + 1)
            visited[i] = False

    return False


tf = False
for i in range(n):
    visited = [False] * n
    res = solve(i, 0)
    visited[i] = False

print(0)
```

<br>

### 💾 느낀점

1.  **깊이가 고정된 탐색**이라 마음이 편했다. 상한이 보이면 완전탐색을 겁낼 이유가 없다.

2.  찾는 즉시 `exit()` 로 끝내는 게 이 문제에서는 제일 깔끔했다.  
    반환값을 위로 올려 보내려면 조건이 지저분해진다.

3.  돌아올 때 방문 표시를 지우는 위치를 재귀 호출 바로 다음에 두는 걸 또 확인했다.  
    `if` 블록 안쪽이냐 바깥이냐에 따라 결과가 달라진다.

4.  "A, B, C, D, E" 라는 표현이 꼭 다섯 명의 이름처럼 보여서 처음엔 복잡하게 생각했는데,  
    결국 **길이 4짜리 단순 경로**라는 한 문장으로 줄어든다.
