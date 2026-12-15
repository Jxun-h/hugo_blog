---
author: ["Jxun-h"]
title: "[BOJ] 1735 분수 합 with Python"
date: "2026-12-15 19:58:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1735" target="_blank">BOJ 1735 분수 합</a>

<br>

### 💡 조건

1.  두 분수 A1/B1, A2/B2가 주어진다.

2.  **두 분수의 합을 기약분수**로 나타내 분자와 분모를 출력한다.

3.  네 수는 모두 30,000 이하의 자연수다.

4.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 7
3 5
```

#### 실행결과 1

```py
31 35
```

<br>

### ⌨️ 문제 풀이

1.  분모를 **최소공배수**로 통분한 뒤 분자를 더한다.

    ```py
    l = lcm(b1, b2)
    res = [a1 * (l // b1) + a2 * (l // b2), l]
    ```

2.  통분한 분수가 기약분수라는 보장이 없으므로,
    마지막에 분자와 분모의 **최대공약수로 나눈다.**

    ```py
    g = gcd(res[0], res[1])
    res[0], res[1] = res[0] // g, res[1] // g
    ```

3.  분모를 단순히 곱해서 통분해도 결과는 같다.
    어차피 마지막에 약분하기 때문이다.

4.  `math.lcm` 과 `math.gcd` 를 쓰면 직접 구현할 필요가 없다.

5.  실수로 바꾸면 오차가 생기므로 분수 그대로 다뤄야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import lcm, gcd

a1, b1 = map(int, stdin.readline().split())
a2, b2 = map(int, stdin.readline().split())

l = lcm(b1, b2)

res = [a1 * (l // b1) + a2 * (l // b2), l]
g = gcd(res[0], res[1])

res[0], res[1] = res[0] // g, res[1] // g

print(*res)
```

<br>

### 💾 느낀점

통분하고 약분하는 분수 계산을 그대로 코드로 옮기는 문제였다.
최소공배수로 통분하든 곱으로 통분하든 마지막 약분이 같은 결과를 만들어 준다는 점이 편했다.
