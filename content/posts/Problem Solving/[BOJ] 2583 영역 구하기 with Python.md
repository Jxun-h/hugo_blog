---
author: ["Jxun-h"]
title: "[BOJ] 2583 영역 구하기 with Python"
date: "2026-12-07 17:05:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2583" target="_blank">BOJ 2583 영역 구하기</a>

<br>

### 💡 조건

1.  눈금의 간격이 1인 M × N(M, N ≤ 100) 크기의 모눈종이가 있다.

2.  이 모눈종이 위에 눈금에 맞추어 **K개의 직사각형**을 그릴 때, 직사각형의 **내부를 제외한 나머지 부분**이 몇 개의 분리된 영역으로 나누어지는지 구한다.

3.  분리된 각 영역의 **넓이**도 함께 구한다.

4.  첫째 줄에 M과 N, 그리고 K가 주어진다. M, N, K는 모두 100 이하의 자연수이다.

5.  둘째 줄부터 K개의 줄에 직사각형의 **왼쪽 아래 꼭짓점의 x, y 좌표**와 **오른쪽 위 꼭짓점의 x, y 좌표**가 주어진다.

6.  모눈종이의 왼쪽 아래 꼭짓점의 좌표는 (0, 0)이고 오른쪽 위 꼭짓점의 좌표는 (N, M)이다.  
    입력되는 K개의 직사각형들이 모눈종이 전체를 채우는 경우는 없다.

7.  첫째 줄에 영역의 개수를, 둘째 줄에 각 영역의 넓이를 **오름차순으로 정렬**하여 출력한다.

8.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 7 3
0 2 4 4
1 1 2 5
4 0 6 2
```

#### 실행결과 1

```py
3
1 7 13
```

<br>

### ⌨️ 문제 풀이

1.  직사각형으로 칠하고 남은 칸들의 **연결 요소 개수와 크기**를 구하는 문제다.  
    어려운 건 탐색이 아니라 **좌표를 배열 인덱스로 옮기는 부분**이다.

2.  배열 `arr` 은 M행 N열로 만든다. 세로가 M, 가로가 N 이기 때문이다.

    ```py
    for step in range(m):
        arr.append([0 for x in range(n)])
    ```

3.  입력으로 들어오는 건 **꼭짓점 좌표**지 칸이 아니다.  
    `(x1, y1)` 부터 `(x2, y2)` 까지의 직사각형은 칸으로 보면 `x1 ≤ x < x2`, `y1 ≤ y < y2` 다.  
    그래서 `range(x1, x2)` 처럼 끝을 포함하지 않는다.

4.  x가 가로, y가 세로이므로 배열에 넣을 때는 **`arr[y][x]`** 로 뒤집어 넣는다.  
    여기서 한 번 꼬이면 답이 전부 틀어진다.

5.  `dfs(x, y)` 는 값이 0인 칸, 즉 **직사각형 바깥**만 타고 퍼진다.  
    방문하면 1로 칠해서 다시 들어오지 않게 한다.

6.  넓이는 `width` 리스트에 1을 하나씩 쌓아서 센다.  
    덩어리 하나가 끝나면 `len(width)` 를 넓이로 기록하고 리스트를 비운다.

    ```py
    result += 1
    w_result.append(len(width))
    width = []
    ```

7.  출력은 영역 개수를 먼저 찍고, `w_result` 를 정렬해 공백으로 이어 붙인다.

8.  M, N이 100 이하라 칸이 최대 1만 개다. 한 덩어리가 통째로 이어질 수 있어 `setrecursionlimit(1000000)` 으로 한도를 크게 올려 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(1000000)

m, n, k = map(int, stdin.readline().split())
arr = []
for step in range(m):
    arr.append([0 for x in range(n)])

for step in range(k):
    x1, y1, x2, y2 = map(int, stdin.readline().rstrip().split())
    for x in range(x1, x2):
        for y in range(y1, y2):
            arr[y][x] = 1


def dfs(x, y):
    if x < 0 or y < 0 or x >= m or y >= n:
        return False

    if arr[x][y] == 0:
        arr[x][y] = 1
        width.append(1)
        dfs(x - 1, y)
        dfs(x, y - 1)
        dfs(x + 1, y)
        dfs(x, y + 1)

        return True

    return False


result = 0
width = []
w_result = []
for x in range(m):
    for y in range(n):
        if dfs(x, y):
            result += 1
            w_result.append(len(width))
            width = []

print(result)
w_result.sort()
print(' '.join(map(str, w_result)))
```

<br>

### 💾 느낀점

1.  탐색보다 **좌표 변환에서 훨씬 많이 헤맨** 문제였다.  
    꼭짓점 좌표와 칸 인덱스가 다르다는 걸 그림으로 그려 보고 나서야 정리가 됐다.

2.  M이 세로고 N이 가로인데 입력 순서가 `M N` 이라 자꾸 헷갈렸다.  
    이런 문제는 배열을 만들 때 주석이라도 달아 두는 게 나을 것 같다.

3.  넓이를 세려고 리스트에 1을 쌓는 방식은 좀 돌아가는 느낌이지만, 덩어리가 끝날 때 비우기만 하면 돼서 실수할 여지가 적었다.

4.  출력이 두 줄이고 두 번째 줄은 정렬해야 한다는 조건을 놓치면 바로 틀린다.  
    출력 형식도 문제의 일부라는 걸 다시 느꼈다.
