---
author: ["Jxun-h"]
title: "[BOJ] 1059 좋은 구간 with Python"
date: "2026-12-09 08:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1059" target="_blank">BOJ 1059 좋은 구간</a>

<br>

### 💡 조건

1.  정수 집합 S와 정수 n이 주어진다.

2.  구간 [A, B]가 **좋은 구간**이려면 A와 B가 양의 정수이고 A < B이며,
    A ≤ x ≤ B를 만족하는 **모든 정수 x가 S에 속하지 않아야** 한다.

3.  **n을 포함하는** 좋은 구간의 개수를 출력한다.

4.  L은 50 이하, S의 원소는 1 이상 1,000 이하이며 중복이 없다. n은 S의 최댓값 이하이다.

5.  **정렬, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
1 7 14 10
2
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
5
4 8 13 24 30
10
```

#### 실행결과 2

```py
5
```

#### 예제 3

```py
5
10 20 30 40 50
30
```

#### 실행결과 3

```py
0
```

#### 예제 4

```py
8
3 7 12 18 25 100 33 1000
59
```

#### 실행결과 4

```py
1065
```

<br>

### ⌨️ 문제 풀이

1.  n이 S에 들어 있으면 n을 포함하는 구간은 전부 조건을 어긴다. 답은 0이다.

2.  그렇지 않다면 n은 **S의 이웃한 두 원소 사이의 빈 구간**에 들어 있다.
    좋은 구간은 그 빈 구간을 벗어날 수 없으므로, 후보는 그 안이 전부다.

3.  그래서 S를 정렬하고 **앞에 0을 하나 넣어 두고** `arr[i] <= n <= arr[i+1]` 인 자리를 찾는다.
    찾은 구간은 `(arr[i] + 1, arr[i+1] - 1)` 이다.

    ```py
    arr.append(0)
    arr.sort()

    for i in range(n):
        if arr[i] <= n <= arr[i + 1]:
            section = (arr[i] + 1, arr[i + 1] - 1)
            break
    ```

4.  0을 미리 넣어 둔 덕분에 **n이 S의 최솟값보다 작은 경우**도 같은 코드로 처리된다.

5.  남은 일은 그 구간 안에서 A < B이면서 n을 품는 (A, B)를 세는 것뿐이다.
    구간 길이가 최대 1,000이라 이중 반복으로도 0.1초 안쪽이다.

6.  세어 보면 `(n - A + 1) × (B - n + 1) - 1` 꼴이 나오지만, 범위가 작아 그냥 돌렸다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

l = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
n = int(stdin.readline())
arr.append(0)
arr.sort()
section = []

for i in range(n):
    if arr[i] <= n <= arr[i + 1]:
        section = (arr[i] + 1, arr[i + 1] - 1)
        break

answer = set()

for i in range(section[0], section[1] + 1):
    for j in range(i + 1, section[1] + 1):
        if i <= n <= j:
            answer.add((i, j))

print(len(answer))
```

<br>

### 💾 느낀점

"좋은 구간"이라는 말이 거창한데 결국 **빈 구간 하나를 찾는 문제**였다.
앞에 0을 넣어 경계를 없애는 처리가 깔끔해서 마음에 들었다.
