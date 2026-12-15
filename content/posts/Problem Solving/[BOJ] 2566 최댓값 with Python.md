---
author: ["Jxun-h"]
title: "[BOJ] 2566 최댓값 with Python"
date: "2026-12-15 17:50:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2566" target="_blank">BOJ 2566 최댓값</a>

<br>

### 💡 조건

1.  9 × 9 격자판에 81개의 수가 주어진다.

2.  **최댓값**과 그 값이 있는 **행 번호와 열 번호**를 출력한다.

3.  최댓값이 두 개 이상이면 그중 한 곳만 출력하면 된다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 23 85 34 17 74 25 52 65
10 7 39 42 88 52 14 72 63
87 42 18 78 53 45 18 84 53
34 28 64 85 12 16 75 36 55
21 77 45 35 28 75 90 76 1
25 87 65 15 28 11 37 28 74
65 27 75 41 7 89 78 64 39
47 47 70 45 23 65 3 41 44
87 13 82 38 31 12 29 29 80
```

#### 실행결과 1

```py
90
5 7
```

<br>

### ⌨️ 문제 풀이

1.  9줄을 읽어 2차원 리스트에 담고 **모든 칸을 훑으면서** 최댓값과 위치를 갱신한다.

2.  행과 열을 한 번에 들고 있어야 해서 위치를 **튜플**에 담았다.

    ```py
    if arr[i][j] >= max_val:
        max_val = arr[i][j]
        ans = (i + 1, j + 1)
    ```

3.  행과 열은 1부터 세므로 둘 다 1을 더한다.

4.  비교에 `>=` 를 써서 같은 값이 또 나오면 **나중 위치**로 바뀐다.
    최댓값이 여럿이면 아무 곳이나 출력해도 되는 문제라 상관없다.

5.  출력은 `print(*ans)` 로 튜플을 풀어 빈칸을 사이에 두고 찍었다.

6.  칸이 81개뿐이라 전부 훑어도 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []

for step in range(9):
    arr.append(list(map(int, stdin.readline().rstrip().split())))

ans = ()
max_val = 0

for i in range(9):
    for j in range(9):
        if arr[i][j] >= max_val:
            max_val = arr[i][j]
            ans = (i + 1, j + 1)

print(max_val)
print(*ans)
```

<br>

### 💾 느낀점

2562의 2차원 판이라 접근은 같고, 위치를 둘로 들고 다니는 부분만 달랐다.
튜플로 묶어 두면 `print(*ans)` 한 줄로 출력이 끝나는 것이 편했다.
