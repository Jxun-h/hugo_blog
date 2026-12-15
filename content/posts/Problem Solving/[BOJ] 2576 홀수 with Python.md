---
author: ["Jxun-h"]
title: "[BOJ] 2576 홀수 with Python"
date: "2026-12-15 17:52:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2576" target="_blank">BOJ 2576 홀수</a>

<br>

### 💡 조건

1.  자연수 **7개**가 한 줄에 하나씩 주어진다.

2.  이 중 **홀수만 골라 그 합**과 **홀수들 중 최솟값**을 차례로 출력한다.

3.  홀수가 하나도 없으면 **-1** 만 출력한다.

4.  주어지는 자연수는 100보다 작다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12
77
38
41
53
92
85
```

#### 실행결과 1

```py
256
41
```

#### 예제 2

```py
2
4
20
32
6
10
8
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  읽으면서 **홀수만 리스트에 모은다.**

    ```py
    if n % 2 != 0:
        arr.append(n)
    ```

2.  모으고 나면 합은 `sum`, 최솟값은 `min` 으로 바로 구할 수 있다.

3.  홀수가 하나도 없으면 리스트가 비어 `min` 이 오류를 낸다.
    그래서 **길이를 먼저 확인**하고 비어 있으면 -1을 출력했다.

    ```py
    if len(arr) > 0:
        ...
    else:
        print(-1)
    ```

4.  합과 최솟값을 따로 변수로 갱신해도 되지만, 수가 7개뿐이라 모아 두고 한 번에 구했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for step in range(7):
    n = int(stdin.readline().rstrip())
    if n % 2 != 0:
        arr.append(n)

if len(arr) > 0:
    print(sum(arr))
    print(min(arr))
else:
    print(-1)
```

<br>

### 💾 느낀점

홀수가 없는 경우를 빠뜨리면 빈 리스트에 `min` 을 불러 오류가 난다.
예외 입력이 따로 예제로 주어져 있어서 조건을 챙길 수 있었다.
