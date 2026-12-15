---
author: ["Jxun-h"]
title: "[BOJ] 1503 세 수 고르기 with Python"
date: "2026-12-15 21:23:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1503" target="_blank">BOJ 1503 세 수 고르기</a>

<br>

### 💡 조건

1.  집합 **S**에 속하지 않는 자연수 x, y, z를 골라 **|N - xyz|** 를 최소로 만든다.

2.  그 최솟값을 출력한다.

3.  N은 1,000 이하, S의 크기는 50 이하, S의 원소는 1,000 이하다.

4.  **브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 2
2 4
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
10 1
1
```

#### 실행결과 2

```py
2
```

#### 예제 3

```py
10 2
1 2
```

#### 실행결과 3

```py
17
```

<br>

### ⌨️ 문제 풀이

1.  N이 1,000 이하이므로 세 수의 곱이 그 근처면 된다.
    **세 수를 모두 돌려 보는** 방식으로 풀었다.

2.  같은 조합을 두 번 보지 않도록 **x ≤ y ≤ z** 순서로 범위를 잡았다.

    ```py
    for i in range(1, 1001):
        for j in range(i, 1001):
            for k in range(j, 1002):
    ```

3.  S에 있는 수는 건너뛴다.

4.  곱이 N을 넘어선 뒤에는 차이가 계속 커지므로, **그 시점에 안쪽 반복을 끊으면** 훨씬 빨라진다.
    제출한 코드는 끊지 않고 끝까지 돈다.

5.  S의 원소를 집합(`set`)에 담으면 `in` 확인이 더 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = []
if m > 0:
    arr = list(map(int, stdin.readline().split()))

ans = int(1e9)

for i in range(1, 1001):
    if i in arr:
        continue
    for j in range(i, 1001):
        if j in arr:
            continue
        for k in range(j, 1002):
            if k in arr:
                continue
            ans = min(ans, abs(n - i * j * k))
print(ans)
```

<br>

### 💾 느낀점

세 수를 모두 돌리는 구조라 범위를 겹치지 않게 잡는 것이 먼저였다.
곱이 N을 넘으면 더 볼 필요가 없다는 가지치기를 넣지 않은 점이 눈에 띄어 함께 적어 두었다.
