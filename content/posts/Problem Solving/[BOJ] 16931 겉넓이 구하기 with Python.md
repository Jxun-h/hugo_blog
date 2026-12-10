---
author: ["Jxun-h"]
title: "[BOJ] 16931 겉넓이 구하기 with Python"
date: "2026-12-10 09:45:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16931" target="_blank">BOJ 16931 겉넓이 구하기</a>

<br>

### 💡 조건

1.  N×M 종이의 각 칸에 **쌓인 정육면체의 개수**가 주어진다.

2.  이렇게 만들어진 3차원 도형의 **겉넓이**를 구한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1
1
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
3 3
1 3 4
2 2 3
1 2 4
```

#### 실행결과 2

```py
60
```

<br>

### ⌨️ 문제 풀이

1.  겉넓이를 **위·아래**, **좌·우**, **앞·뒤** 세 방향에서 보이는 넓이로 나눠 생각했다.

2.  위에서 본 넓이는 쌓인 높이와 상관없이 **칸의 수 N×M** 이고, 아래도 같다.

3.  왼쪽에서 볼 때는 줄마다 왼쪽부터 훑으며 **앞 칸보다 높아진 만큼**만 새로 보인다.

    ```py
    if arr[i][j - 1] < arr[i][j]:
        left += arr[i][j] - arr[i][j - 1]
    ```

4.  맨 앞 칸은 비교 대상이 없으므로 높이 전체가 보인다.

5.  앞에서 보는 넓이도 같은 방식으로 열 방향을 훑어 구한다.

6.  세 방향 모두 반대쪽에서도 같은 넓이가 보이므로 합에 2를 곱한다.

    ```py
    answer = 2 * (up + left + front)
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = [list(map(int, stdin.readline().split())) for _ in range(n)]

up = n * m
left = 0
for i in range(n):
    for j in range(m):
        if j == 0:
            left += arr[i][j]
        else:
            if arr[i][j - 1] < arr[i][j]:
                left += arr[i][j] - arr[i][j - 1]

front = 0
for j in range(m):
    for i in range(n):
        if i == 0:
            front += arr[i][j]
        else:
            if arr[i - 1][j] < arr[i][j]:
                front += arr[i][j] - arr[i - 1][j]

answer = 2 * (up + left + front)
print(answer)
```

<br>

### 💾 느낀점

입체를 다루는 문제지만 세 방향에서 본 넓이로 쪼개면 2차원 배열 훑기 두 번으로 끝났다.
한쪽에서 본 넓이와 반대쪽에서 본 넓이가 같다는 점이 계산을 절반으로 줄여 줬다.
