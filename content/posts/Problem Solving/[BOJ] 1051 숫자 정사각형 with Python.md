---
author: ["Jxun-h"]
title: "[BOJ] 1051 숫자 정사각형 with Python"
date: "2026-12-09 11:02:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1051" target="_blank">BOJ 1051 숫자 정사각형</a>

<br>

### 💡 조건

1.  N×M 직사각형의 각 칸에 한 자리 숫자가 적혀 있다.

2.  **네 꼭짓점의 수가 모두 같은 가장 큰 정사각형**의 넓이를 구한다.

3.  정사각형은 행 또는 열에 **평행**해야 한다.

4.  N과 M은 50 이하다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 5
42101
22100
22101
```

#### 실행결과 1

```py
9
```

#### 예제 2

```py
2 2
12
34
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
2 4
1255
3455
```

#### 실행결과 3

```py
4
```

#### 예제 4

```py
1 10
1234567890
```

#### 실행결과 4

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  크기가 50×50 이하라 **모든 왼쪽 위 꼭짓점과 모든 변의 길이**를 다 해 봐도 된다.

2.  시작 칸 `(x, y)` 를 정하고, 변의 길이를 뜻하는 `k` 를 0부터 늘려 간다.

3.  늘리다가 **격자 밖으로 나가면** 더 볼 필요가 없으므로 멈춘다.

    ```py
    if x + k >= n or k + y >= m:
        break
    ```

4.  나머지 세 꼭짓점이 시작 칸과 같은 수인지 확인한다.
    오른쪽 위, 왼쪽 아래, 오른쪽 아래 세 곳이다.

    ```py
    if arr[x][y] != arr[x][k + y] or arr[x][y] != arr[x + k][y] or arr[x][y] != arr[x + k][y + k]:
        continue
    ```

5.  하나라도 다르면 그 크기는 건너뛰고 **더 큰 크기를 계속 확인**한다.
    여기서 `break` 를 쓰면 더 큰 정사각형을 놓친다.

6.  네 꼭짓점이 모두 같으면 넓이 `(k+1)의 제곱` 으로 최댓값을 갱신한다.

7.  한 칸짜리 정사각형은 항상 조건을 만족하므로 답이 최소 1이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())

arr = [[0] * 51 for _ in range(51)]

for i in range(n):
    data = list(map(int, list(stdin.readline().rstrip())))
    for j in range(len(data)):
        arr[i][j] = data[j]


visited = []
ans = 0

for x in range(n):
    for y in range(m):
        for k in range(51):
            if x + k >= n or k + y >= m:
                break

            if arr[x][y] != arr[x][k + y] or arr[x][y] != arr[x + k][y] or arr[x][y] != arr[x + k][y + k]:
                continue

            ans = max(ans, (k + 1) * (k + 1))

print(ans)
```

<br>

### 💾 느낀점

꼭짓점만 보면 되기 때문에 정사각형 안쪽은 아예 볼 필요가 없다는 점이 이 문제의 포인트였다.
조건이 어긋났을 때 `break` 가 아니라 `continue` 로 넘어가야 한다는 것이, 가장 틀리기 쉬운 자리라고 느꼈다.
