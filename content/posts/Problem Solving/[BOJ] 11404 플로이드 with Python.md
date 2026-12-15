---
author: ["Jxun-h"]
title: "[BOJ] 11404 플로이드 with Python"
date: "2026-12-15 22:17:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "플로이드-워셜", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11404" target="_blank">BOJ 11404 플로이드</a>

<br>

### 💡 조건

1.  도시 n개와 버스 m개가 있다. 버스마다 **시작 도시, 도착 도시, 비용**이 주어진다.

2.  **모든 도시 쌍**에 대해 최소 비용을 구해 행렬로 출력한다.

3.  갈 수 없으면 0을 출력한다.

4.  **플로이드-워셜, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
14
1 2 2
1 3 3
1 4 1
1 5 10
2 4 2
3 4 1
3 5 1
4 5 3
3 5 10
3 1 8
1 4 2
5 1 7
3 4 2
5 2 4
```

#### 실행결과 1

```py
0 2 3 1 4 
12 0 15 2 5 
8 5 0 1 1 
10 7 13 0 3 
7 4 10 6 0 
```

<br>

### ⌨️ 문제 풀이

1.  모든 쌍의 최단 거리이므로 **플로이드-워셜**이 맞다.

2.  같은 도시 쌍에 버스가 여러 대 있을 수 있으므로, 읽을 때 **더 싼 쪽만** 남긴다.

    ```py
    if c < arr[a][b]:
        arr[a][b] = c
    ```

3.  자기 자신까지의 거리는 0으로 초기화한다.

4.  거쳐 가는 도시 k를 **가장 바깥 반복**에 두어야 한다.

    ```py
    for k in range(1, n + 1):
        for a ...:
            for b ...:
                arr[a][b] = min(arr[a][b], arr[a][k] + arr[k][b])
    ```

5.  마지막에 초기값(아주 큰 수)이 그대로면 갈 수 없는 것이므로 0으로 바꿔 출력한다.

6.  n이 100 이하라 100만 번 정도면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solution(n, m):
    inf = int(1e9)
    arr = [[inf] * (n + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for j in range(1, n + 1):
            if i == j:
                arr[i][j] = 0

    for _ in range(m):
        a, b, c = map(int, stdin.readline().split())
        if c < arr[a][b]:
            arr[a][b] = c

    for k in range(1, n + 1):
        for a in range(1, n + 1):
            for b in range(1, n + 1):
                arr[a][b] = min(arr[a][b], arr[a][k] + arr[k][b])

    for i in range(1, n + 1):
        for j in range(1, n + 1):
            if arr[i][j] == inf:
                print(0, end=' ')
            else:
                print(arr[i][j], end=' ')
        print()


solution(int(stdin.readline()), int(stdin.readline()))
```

<br>

### 💾 느낀점

플로이드-워셜의 기본 형태를 묻는 문제라, 중복 간선과 도달 불가 처리만 챙기면 됐다.
k를 바깥에 두는 이유를 설명할 수 있어야 비로소 외운 것이 아니게 된다.
