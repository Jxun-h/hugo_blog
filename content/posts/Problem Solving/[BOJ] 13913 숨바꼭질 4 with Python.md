---
author: ["Jxun-h"]
title: "[BOJ] 13913 숨바꼭질 4 with Python"
date: "2026-12-07 18:16:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13913" target="_blank">BOJ 13913 숨바꼭질 4</a>

<br>

### 💡 조건

1.  수빈이는 현재 점 N(0 ≤ N ≤ 100,000)에 있고 동생은 점 K(0 ≤ K ≤ 100,000)에 있다.

2.  수빈이의 위치가 X일 때 **걷는다면 1초 후에 X-1 또는 X+1**, **순간이동을 하면 1초 후에 2\*X** 의 위치로 이동한다.

3.  첫째 줄에 수빈이가 동생을 찾는 **가장 빠른 시간**을 출력한다.

4.  둘째 줄에 **어떻게 이동해야 하는지** 공백으로 구분해 출력한다.

5.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 17
```

#### 실행결과 1

```py
4
5 10 9 18 17
```

#### 예제 2

```py
0 100000
```

#### 실행결과 2

```py
22
0 1 2 3 6 12 24 48 96 97 194 195 390 780 781 1562 3124 3125 6250 12500 25000 50000 100000
```

<br>

### ⌨️ 문제 풀이

1.  최단 시간 구하기는 앞선 숨바꼭질과 같고, 여기에 **경로를 복원해서 출력**하는 일이 붙었다.

2.  경로를 복원하려면 **각 자리에 어디서 왔는지**를 적어 둬야 한다.  
    그 역할을 `parent` 배열이 한다.

    ```py
    ways[i] = ways[now] + 1
    parent[i] = now
    ```

3.  `ways` 는 걸린 시간이자 방문 표시다. -1 이면 아직 안 가 본 자리다.

4.  큐에서 꺼낸 값이 `k` 면 `ways[k]` 가 답이고, 거기서부터 `parent` 를 타고 **거꾸로 올라가면** 경로가 나온다.

    ```py
    res = now
    for _ in range(ways[k] + 1):
        ans.append(res)
        res = parent[res]
    ```

5.  경로의 길이는 **시간보다 하나 많다.** 시작 자리까지 포함해야 하기 때문이다.

6.  거꾸로 모았으므로 출력할 때 `ans[::-1]` 로 뒤집는다.

7.  N과 K가 같으면 이동이 없으므로 0과 N 하나만 출력하고 바로 끝낸다.

    ```py
    if n == k:
        print(ways[n])
        print(n)
        exit()
    ```

8.  문제가 "아무 경로나" 허용하므로 다음 자리를 보는 순서는 답에 영향을 주지 않는다.

9.  `parent` 를 0으로 초기화해 두었는데, 시작 자리의 부모를 쓰지 않으므로 문제가 없다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, k = map(int, stdin.readline().split())
ways = [-1 for x in range(int(1e5) + 1)]
parent = [0 for x in range(int(1e5) + 1)]


def solve():
    global ans

    q = deque()
    q.append(n)
    ways[n] = 0

    if n == k:
        print(ways[n])
        print(n)
        exit()

    while q:
        now = q.popleft()

        if now == k:
            print(ways[k])
            ans = []
            res = now
            for _ in range(ways[k] + 1):
                ans.append(res)
                res = parent[res]
            print(*ans[::-1])
            break

        for i in [now * 2, now - 1, now + 1]:
            if -1 < i < 100001:
                if ways[i] == -1:
                    ways[i] = ways[now] + 1
                    parent[i] = now
                    q.append(i)


solve()
```

<br>

### 💾 느낀점

1.  **경로 복원**을 제대로 써 본 첫 문제였다.  
    `parent` 배열 하나만 더 들고 다니면 되는 건데, 처음엔 큐에 경로를 통째로 넣을 생각부터 했다.

2.  10만 개 자리에 경로를 전부 들고 다녔으면 메모리가 터졌을 것이다.  
    **"어디서 왔는지만 적어 두고 나중에 거슬러 올라간다"** 는 방식이 왜 표준인지 알 것 같았다.

3.  경로 길이가 시간보다 하나 많다는 걸 놓쳐서 출력이 한 칸 모자랐다.  
    `ways[k] + 1` 로 고치고 나서야 맞았다.

4.  N과 K가 같은 경우를 따로 빼 두지 않으면 `parent` 를 거슬러 올라가다가 이상한 값이 섞인다.  
    시작과 끝이 같은 입력은 역시 따로 챙겨야 한다.
