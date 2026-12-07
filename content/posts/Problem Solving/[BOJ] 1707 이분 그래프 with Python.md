---
author: ["Jxun-h"]
title: "[BOJ] 1707 이분 그래프 with Python"
date: "2026-12-07 16:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1707" target="_blank">BOJ 1707 이분 그래프</a>

<br>

### 💡 조건

1.  그래프의 정점의 집합을 둘로 분할하여, 각 집합에 속한 정점끼리는 서로 인접하지 않도록 분할할 수 있을 때 그러한 그래프를 **이분 그래프(Bipartite Graph)** 라 부른다.

2.  그래프가 입력으로 주어졌을 때 **이분 그래프인지 아닌지** 판별한다.

3.  첫째 줄에 테스트 케이스의 개수 K(2 ≤ K ≤ 5)가 주어진다.

4.  각 테스트 케이스의 첫째 줄에는 정점의 개수 V(1 ≤ V ≤ 20,000)와 간선의 개수 E(1 ≤ E ≤ 200,000)가 주어진다.

5.  이어서 E개의 줄에 인접한 두 정점의 번호 u, v (u ≠ v)가 주어진다.

6.  K개의 줄에 걸쳐 이분 그래프이면 **YES**, 아니면 **NO** 를 출력한다.

7.  **BFS, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 2
1 3
2 3
4 4
1 2
2 3
3 4
4 2
```

#### 실행결과 1

```py
YES
NO
```

<br>

### ⌨️ 문제 풀이

1.  이분 그래프는 결국 **두 가지 색으로 칠할 수 있느냐**의 문제다.  
    인접한 정점끼리 색이 다르게만 칠해지면 이분 그래프다.

2.  색을 1과 -1 두 개로 쓰면 **부호만 뒤집어서** 다음 색을 만들 수 있다.  
    `visited` 를 방문 표시와 색 표시로 같이 쓰는 셈이다.

    ```py
    visited[node] = visited[now] * -1
    ```

3.  0은 아직 칠하지 않은 상태다. 처음 시작하는 정점만 1로 칠하고 큐에 넣는다.

4.  큐에서 꺼낸 `now` 의 이웃 중 0인 곳은 반대 색을 칠하고 큐에 넣는다.

5.  이미 칠해져 있는데 **색이 같으면** 두 색으로 나눌 수 없다는 뜻이라 바로 `False` 를 돌려준다.

    ```py
    elif visited[node] == visited[now]:
        return False
    ```

6.  그래프가 **연결되어 있다는 보장이 없으므로** 1번부터 V번까지 돌면서 아직 안 칠한 정점이 있으면 거기서 다시 시작한다.

7.  한 덩어리라도 실패하면 전체가 이분 그래프가 아니므로 `ans` 를 False 로 두고 바로 빠져나온다.

8.  테스트 케이스마다 `arr` 과 `visited` 를 새로 만든다. 앞 케이스의 색이 남아 있으면 엉뚱한 답이 나온다.

9.  정점 20,000 간선 200,000 이 다섯 묶음이라 입력이 꽤 크다.  
    `stdin.readline` 으로 받아야 시간 안에 들어온다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin


def solve(i):
    q = deque()
    q.append(i)
    visited[i] = 1

    while q:
        now = q.popleft()
        for node in arr[now]:
            if visited[node] == 0:
                q.append(node)
                visited[node] = visited[now] * -1

            elif visited[node] == visited[now]:
                return False

    return True


for _ in range(int(stdin.readline())):
    v, e = map(int, stdin.readline().split())
    arr = [[] for _ in range(v + 1)]
    for __ in range(e):
        a, b = map(int, stdin.readline().split())
        arr[a].append(b)
        arr[b].append(a)

    visited = [0 for _ in range(v + 1)]
    ans = True
    for i in range(1, v + 1):
        if visited[i] == 0:
            if not solve(i):
                ans = False
                break

    print('YES' if ans else 'NO')
```

<br>

### 💾 느낀점

1.  "이분 그래프"라는 말이 어렵게 들렸는데, **두 색 칠하기**라고 바꿔 생각하니 바로 풀렸다.  
    용어에 겁먹지 말아야겠다.

2.  색을 1과 -1로 두고 곱해서 뒤집는 방식이 마음에 들었다.  
    0, 1 로 두고 `1 - color` 를 쓰는 것보다 방문 여부와 섞이지 않아 안전하다.

3.  그래프가 여러 덩어리로 나뉘어 있을 수 있다는 걸 놓치면 절반만 검사하게 된다.  
    문제에 연결 그래프라는 말이 없으면 항상 바깥 반복을 돌려야 한다.

4.  입력이 20만 줄이라 `input()` 으로 받으면 그것만으로도 버거웠을 것 같다.  
    이 정도 크기부터는 `stdin.readline` 이 선택이 아니라 필수인 것 같다.
