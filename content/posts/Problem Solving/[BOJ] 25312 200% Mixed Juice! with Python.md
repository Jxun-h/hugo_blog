---
author: ["Jxun-h"]
title: "[BOJ] 25312 200% Mixed Juice! with Python"
date: "2026-12-08 19:59:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25312" target="_blank">BOJ 25312 200% Mixed Juice!</a>

<br>

### 💡 조건

1.  i번째 병에는 음료수가 wi ℓ, 설탕이 vi mg 들어 있다.

2.  일부 병만 쓰거나 **한 병의 일부만** 써도 된다.
    ai ℓ만큼 쓰면 설탕은 `(ai / wi) × vi` mg만큼 들어간다.

3.  총용량이 **정확히 M ℓ**인 혼합 음료수의 설탕량 최댓값을 **기약분수 a/b** 로 출력한다.

4.  N은 100,000 이하이고 wi, vi는 100,000 이하이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 6
2 3
3 5
5 8
```

#### 실행결과 1

```py
49/5
```

<br>

### ⌨️ 문제 풀이

1.  병을 쪼개 쓸 수 있으므로 **분할 가능 배낭** 문제다.
    **1ℓ당 설탕이 많은 병부터** 담으면 그것이 곧 최댓값이다.

2.  코드는 `w / v` 기준으로 내림차순 정렬한 뒤 `pop()` 으로 **뒤에서부터** 꺼낸다.
    `w / v` 가 작다는 것은 곧 **1ℓ당 설탕이 많다**는 뜻이다.

3.  남은 용량보다 병이 작으면 통째로 쓰고 설탕을 전부 더한다.
    병이 더 크면 남은 만큼만 비율로 더하고 끝낸다.

    ```py
    if juice_w <= m:
        m -= juice_w
        res += Fraction(juice_v, 1)

    else:
        res += Fraction(m * juice_v, juice_w)
        m = 0
    ```

4.  소수로 계산하면 오차가 생기므로 `fractions.Fraction` 을 썼다.
    더할 때마다 **기약분수로 자동 정리**되어 그대로 출력할 수 있다.

5.  분모가 1이면 `Fraction` 이 `/1` 없이 찍히기 때문에 직접 붙여 준다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from fractions import Fraction

n, m = map(int, stdin.readline().split())
juice = []

for _ in range(n):
    juice.append(tuple(map(int, stdin.readline().split())))

juice.sort(key=lambda x: (x[0] / x[1]), reverse=True)

res = 0

while m != 0 and juice:
    juice_w, juice_v = juice.pop()

    if juice_w <= m:
        m -= juice_w
        res += Fraction(juice_v, 1)

    else:
        res += Fraction(m * juice_v, juice_w)
        m = 0

answer = str(res)
if '/' in answer:
    print(answer)
else:
    print(answer + '/1')
```

<br>

### 💾 느낀점

분할 가능 배낭이라는 걸 알아보면 정렬 한 줄인데, 출력이 기약분수라 계산을 분수로 끌고 가야 했다.
`Fraction` 을 쓰니 약분을 직접 할 일이 없어서 편했다.
