---
author: ["Jxun-h"]
title: "[BOJ] 2783 삼각 김밥 with Python"
date: "2026-12-15 17:58:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2783" target="_blank">BOJ 2783 삼각 김밥</a>

<br>

### 💡 조건

1.  편의점마다 삼각 김밥 가격이 **"Y그램 당 X원"** 으로 주어진다.

2.  세븐25와 다른 N개 편의점 중 **1,000그램을 가장 싸게 사는 값**을 출력한다.

3.  여러 편의점에서 나눠 사도 되지만, 결국 **그램당 가격이 가장 싼 곳**에서 사면 된다.

4.  N은 100 이하이고, **정답과의 오차는 0.01까지 허용**된다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 100
3
4 100
3 100
7 100
```

#### 실행결과 1

```py
30.0
```

#### 예제 2

```py
13 6
5
56 679
35 120
99 999
56 73
37 532
```

#### 실행결과 2

```py
69.54887218045113
```

#### 예제 3

```py
100 5
3
99 8
65 14
78 10
```

#### 실행결과 3

```py
4642.857142857143
```

<br>

### ⌨️ 문제 풀이

1.  편의점마다 **1,000그램을 살 때의 값**을 구해 두고 그중 최솟값을 고르면 된다.

    ```py
    price.append(seven25[0] * (1000 / seven25[1]))
    ```

2.  Y그램에 X원이므로 1그램은 `X / Y` 원이고, 1,000그램은 거기에 1,000을 곱한 값이다.

3.  나눠 사도 된다는 조건이 있지만, 섞어 사면 더 싼 쪽의 비율이 줄어들 뿐이라
    **가장 싼 한 곳에서 전부 사는 것**이 최선이다.

4.  세븐25의 가격을 먼저 리스트에 넣고 나머지를 이어 담은 뒤 `min` 을 썼다.

5.  실행결과의 소수 자릿수가 예제와 다른데, **오차 0.01까지 허용**되는 문제라 그대로 통과한다.
    자릿수를 맞추려면 `round` 나 형식 지정으로 두 자리까지 끊으면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

price = []
seven25 = list(map(int, stdin.readline().rstrip().split()))
price.append(seven25[0] * (1000 / seven25[1]))

n = int(stdin.readline().rstrip())

another = []
for step in range(n):
    another.append(list(map(int, stdin.readline().rstrip().split())))

for step in range(n):
    price.append(another[step][0] * (1000 / another[step][1]))

print(min(price))
```

<br>

### 💾 느낀점

나눠 사도 된다는 조건 때문에 조합을 고민했는데, 그램당 가격으로 바꿔 보면 고를 것이 하나뿐이었다.
단위를 통일하는 것만으로 문제의 복잡해 보이던 부분이 사라지는 유형이었다.
