---
author: ["Jxun-h"]
title: "[BOJ] 11403 경로 찾기 with Python"
date: "2026-12-15 22:17:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "플로이드-워셜", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11403" target="_blank">BOJ 11403 경로 찾기</a>

<br>

### 💡 조건

1.  가중치 없는 방향 그래프가 **인접 행렬**로 주어진다.

2.  모든 쌍 (i, j)에 대해 **i에서 j로 가는 경로가 있는지** 구한다.

3.  결과를 인접 행렬 형식으로 출력한다.

4.  **플로이드-워셜, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
0 1 0
0 0 1
1 0 0
```

#### 실행결과 1

```py
1 1 1
1 1 1
1 1 1
```

#### 예제 2

```py
7
0 0 0 1 0 0 0
0 0 0 0 0 0 1
0 0 0 0 0 0 0
0 0 0 0 1 1 0
1 0 0 0 0 0 0
0 0 0 0 0 0 1
0 0 1 0 0 0 0
```

#### 실행결과 2

```py
1 0 1 1 1 1 1
0 0 1 0 0 0 1
0 0 0 0 0 0 0
1 0 1 1 1 1 1
1 0 1 1 1 1 1
0 0 1 0 0 0 1
0 0 1 0 0 0 0
```

<br>

### ⌨️ 문제 풀이

1.  거리 대신 **도달 가능 여부**를 플로이드-워셜로 구한다.

2.  k를 거쳐 갈 수 있으면 1로 표시한다.

    ```py
    if arr[p][k] and arr[k][j]:
        arr[p][j] = 1
    ```

3.  이미 1인 자리는 그대로 두어야 한다.
    제출한 코드는 `else` 에서 기존 값을 유지하도록 썼다.

4.  정점이 100개 이하라 삼중 반복이 100만 번 정도로 끝난다.

5.  각 정점에서 BFS나 DFS를 돌려도 되지만, 인접 행렬로 주어지므로 플로이드가 더 자연스럽다.

6.  "길이가 양수인 경로"이므로 **자기 자신으로 돌아오는 경우도** 사이클이 있으면 1이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = []

for i in range(n):
    arr.append(list(map(int, stdin.readline().split())))

for k in range(n):
    for p in range(n):
        for j in range(n):
            if arr[p][k] and arr[k][j]:
                arr[p][j] = 1
            else:
                arr[p][j] = 0 if arr[p][j] != 1 else 1

for i in range(n):
    print(*arr[i])
```

<br>

### 💾 느낀점

거리 대신 참·거짓을 올리는 플로이드-워셜이라, 같은 틀에 연산만 바꾸면 되는 문제였다.
자기 자신으로 가는 칸이 사이클 여부를 나타낸다는 점이 이 문제의 재미있는 부분이었다.
