---
author: ["Jxun-h"]
title: "[BOJ] 9417 최대 GCD with Python"
date: "2026-12-15 21:05:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9417" target="_blank">BOJ 9417 최대 GCD</a>

<br>

### 💡 조건

1.  정수 **M개**가 주어진다.

2.  **모든 두 수 쌍의 최대공약수 중 가장 큰 값**을 출력한다.

3.  M은 100 미만이고, 수는 2^31 범위다.

4.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
10 20 30 40
7 5 12
125 15 25
```

#### 실행결과 1

```py
20
1
25
```

<br>

### ⌨️ 문제 풀이

1.  M이 100 미만이라 쌍이 5,000개 정도다. **모두 계산해도** 된다.

2.  `itertools.permutations` 로 두 개씩 뽑아 최대공약수를 구하고 최댓값을 갱신했다.

    ```py
    for x, y in list(set(permutations(arr, 2))):
        ans = max(ans, gcd(x, y))
    ```

3.  순열을 쓰면 (a, b)와 (b, a)가 모두 나오는데, 최대공약수는 순서와 무관하므로 결과는 같다.
    `combinations` 를 쓰면 절반만 확인한다.

4.  `math.gcd` 가 유클리드 호제법으로 빠르게 구해 준다.

5.  같은 수가 두 번 들어 있으면 그 수 자체가 최대공약수가 되는데, 순열로 뽑으면 자연히 포함된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import permutations
from math import gcd

for _ in range(int(stdin.readline())):
    arr = list(map(int, stdin.readline().split()))
    ans = 0
    for x, y in list(set(permutations(arr, 2))):
        ans = max(ans, gcd(x, y))
    print(ans)
```

<br>

### 💾 느낀점

쌍이 많지 않아 전부 계산하면 되는 문제라, 표준 라이브러리 두 개로 끝났다.
`permutations` 대신 `combinations` 를 썼다면 계산을 절반으로 줄일 수 있었다.
