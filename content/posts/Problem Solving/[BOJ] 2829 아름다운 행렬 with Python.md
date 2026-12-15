---
author: ["Jxun-h"]
title: "[BOJ] 2829 아름다운 행렬 with Python"
date: "2026-12-15 21:56:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2829" target="_blank">BOJ 2829 아름다운 행렬</a>

<br>

### 💡 조건

1.  N × N 행렬에서 **부분 정사각행렬**을 고른다.

2.  **주 대각선의 합 A**에서 **반대 대각선의 합 B**를 뺀 값이 아름다운 정도다.

3.  그 값의 **최댓값**을 출력한다.

4.  **누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 
1 -2
4 5
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
3
1 2 3
4 5 6
7 8 9
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
3
-3 4 5
7 9 -2
1 0 -6
```

#### 실행결과 3

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  부분 행렬마다 대각선을 직접 더하면 느리다.
    **대각선 방향 누적 합**을 미리 만들어 둔다.

2.  주 대각선 방향은 왼쪽 위에서 오른쪽 아래로 이어지므로, 그 방향으로 누적한다.

    ```py
    psum1[i][j] = arr[i][j] + psum1[i - 1][j - 1]
    ```

3.  반대 대각선은 오른쪽 위에서 왼쪽 아래로 이어지므로 인덱스가 반대로 간다.

    ```py
    psum2[i][j] = arr[i][j] + psum2[i - 1][j + 1]
    ```

4.  그러면 어떤 부분 행렬의 대각선 합도 **뺄셈 한 번**으로 구해진다.

5.  시작 위치와 크기를 모두 돌며 최댓값을 고른다.

6.  행렬의 가장자리에서 인덱스가 범위를 벗어나지 않도록 **0번 행과 열을 비워** 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = [[0] * (n + 1)]
for i in range(n):
    arr.append([0] + list(map(int, stdin.readline().split())))

psum1 = [[0] * (n + 1) for _ in range(n + 1)]
for i in range(1, n + 1):
    for j in range(1, n + 1):
        psum1[i][j] = arr[i][j] + psum1[i - 1][j - 1]

psum2 = [[0] * (n + 1) for _ in range(n + 1)]
for i in range(1, n+1):
    for j in range(1, n + 1):
        if j != n:
            psum2[i][j] = arr[i][j] + psum2[i - 1][j + 1]
        else:
            psum2[i][j] = arr[i][j]

ans = 0
for length in range(2, n + 1):
    for r in range(2, n + 1):
        for c in range(2, n + 1):
            if r - length + 1 <= 0 or c - length + 1 <= 0:
                continue

            psum1_val = psum1[r][c]
            if 0 < r - length < n + 1 and 0 < c - length < n + 1:
                psum1_val -= psum1[r - length][c - length]

            psum2_val = psum2[r][c - length + 1]
            if 0 < r - length < n + 1 and 0 < c + 1 < n + 1:
                psum2_val -= psum2[r - length][c + 1]

            ans = max(ans, psum1_val - psum2_val)

print(ans)
```

<br>

### 💾 느낀점

대각선 방향으로도 누적 합을 만들 수 있다는 점이 이 문제의 핵심이었다.
방향이 둘이라 인덱스가 각각 어느 쪽으로 가는지 종이에 그려 보고 나서야 식이 정리됐다.
