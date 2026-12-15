---
author: ["Jxun-h"]
title: "[BOJ] 2436 공약수 with Python"
date: "2026-12-15 20:21:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2436" target="_blank">BOJ 2436 공약수</a>

<br>

### 💡 조건

1.  **최대공약수 A**, **최소공배수 B**가 주어진다.

2.  그런 두 자연수를 구해 **작은 수부터** 출력한다.

3.  여러 쌍이 가능하면 **두 수의 합이 최소**인 쌍을 출력한다.

4.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 180
```

#### 실행결과 1

```py
30 36
```

#### 예제 2

```py
2 86486400
```

#### 실행결과 2

```py
11648 14850
```

<br>

### ⌨️ 문제 풀이

1.  두 수는 `A × x`, `A × y` 꼴이고, **x와 y는 서로소**여야 한다.
    그래야 최대공약수가 정확히 A가 된다.

2.  최소공배수가 B이므로 `A × x × y = B`, 즉 **x × y = B / A** 다.

    ```py
    temp = b // a
    ```

3.  그래서 `B/A` 를 **서로소인 두 수의 곱**으로 나누는 경우를 찾으면 된다.

    ```py
    if temp % i == 0 and gcd(i, temp // i) == 1:
        aa, bb = i, temp // i
    ```

4.  합이 최소가 되려면 두 수가 **가장 가까워야** 한다.
    i를 1부터 √(B/A)까지 올려 가며 마지막으로 찾은 쌍이 그 조건을 만족한다.

5.  마지막에 A를 곱해 원래 수로 되돌린다.

6.  B가 A로 나누어떨어지지 않으면 답이 없는데, 이 문제는 그런 입력을 주지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import gcd

a, b = map(int, stdin.readline().split())
temp = b // a
aa, bb = int(1e9), int(1e9)

for i in range(1, b):
    if i * i > temp:
        break

    if temp % i == 0:
        if gcd(i, temp // i) == 1:
            aa, bb = i, temp // i

print(aa * a, bb * a)
```

<br>

### 💾 느낀점

최대공약수로 나눠 서로소 쌍 문제로 바꾸는 과정이 이 문제의 핵심이었다.
합이 최소인 쌍이 곱이 같을 때 가장 가까운 쌍이라는 점은 3276에서도 쓴 성질이라 익숙했다.
