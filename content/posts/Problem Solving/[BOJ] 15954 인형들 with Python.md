---
author: ["Jxun-h"]
title: "[BOJ] 15954 인형들 with Python"
date: "2026-12-15 19:42:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15954" target="_blank">BOJ 15954 인형들</a>

<br>

### 💡 조건

1.  인형 N개의 선호도가 일렬로 주어진다.

2.  **K개 이상의 연속한 구간** 중 선호도의 **표준편차가 최소**인 구간을 고른다.

3.  그 최소 표준편차를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
1 2 3 4 5
```

#### 실행결과 1

```py
0.816496580927726
```

#### 예제 2

```py
10 3
1 4 1 5 9 2 6 5 3 5
```

#### 실행결과 2

```py
0.9428090415820634
```

<br>

### ⌨️ 문제 풀이

1.  구간의 **시작 위치와 길이**를 모두 바꿔 가며 표준편차를 구하고 가장 작은 값을 고른다.

    ```py
    for i in range(n - k + 1):
        for j in range(n - k - i + 2):
            temp = arr[i:i + k + j]
    ```

2.  표준편차는 **분산의 제곱근**이다.
    분산은 각 값에서 평균을 뺀 제곱의 평균이다.

    ```py
    res += (i - m) ** 2
    return res / len(l)
    ```

3.  제곱근은 마지막에 한 번만 취하면 된다.
    **분산이 작은 구간이 곧 표준편차도 작은 구간**이기 때문이다.

4.  구간 길이가 K 이상이어야 하므로 안쪽 반복의 시작 길이를 K로 두었다.

5.  N이 작아 모든 구간을 확인해도 되는 크기다.
    구간 합과 제곱합을 미리 구해 두면 구간마다의 계산을 상수 시간으로 줄일 수 있다.

<br>

### 🖥 소스 코드

```py
from math import sqrt
from sys import stdin

n, k = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))
answer = int(1e9)


def get_val(m, l):
    res = 0

    for i in l:
        res += (i - m) ** 2

    return res / len(l)


res_list = []

for i in range(n - k + 1):
    for j in range(n - k - i + 2):
        temp = arr[i:i + k + j]
        m = sum(temp) / len(temp)
        res = get_val(m, temp)
        res_list.append(res)

answer = min(res_list)

print(sqrt(answer))
```

<br>

### 💾 느낀점

표준편차의 정의를 그대로 옮기면 되는 문제라, 어려운 부분은 구간을 빠짐없이 도는 반복 범위였다.
마지막에만 제곱근을 취하면 된다는 점은 비교만 필요한 문제에서 자주 쓰이는 요령이다.
