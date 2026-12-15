---
author: ["Jxun-h"]
title: "[BOJ] 6131 완전 제곱수 with Python"
date: "2026-12-15 20:48:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6131" target="_blank">BOJ 6131 완전 제곱수</a>

<br>

### 💡 조건

1.  **A² = B² + N** 을 만족하는 (A, B) 쌍의 개수를 구한다.

2.  A와 B는 **1 이상 500 이하**이고 B ≤ A다.

3.  N은 1,000 이하다.

4.  **수학, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  A와 B의 범위가 500 이하라 **모두 대입해 봐도** 25만 번이면 끝난다.

    ```py
    for b in range(1, 501):
        for a in range(1, 501):
            if (a ** 2) == ((b ** 2) + n):
                result += 1
    ```

2.  제곱한 채로 비교하므로 제곱근을 쓰지 않아 오차가 없다.

3.  식을 `(A - B)(A + B) = N` 으로 바꾸면 **N의 약수 쌍**을 찾는 문제가 된다.
    두 인수의 홀짝이 같아야 A와 B가 정수가 되므로, 그 조건으로 세면 훨씬 빠르다.

4.  B를 정하면 A는 하나로 정해지므로 반복을 한 겹으로 줄일 수도 있다.

5.  B ≤ A 조건은 N이 양수라 자동으로 만족된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
result = 0

for b in range(1, 501):
    for a in range(1, 501):
        if (a ** 2) == ((b ** 2) + n):
            result += 1

print(result)
```

<br>

### 💾 느낀점

범위가 작아 전부 대입하는 것으로 충분했지만, 제곱의 차를 곱으로 바꾸는 접근도 같이 정리해 두었다.
1484(다이어트)에서도 같은 변형을 썼던 터라, 제곱의 차가 나오면 인수분해를 먼저 떠올리게 된다.
