---
author: ["Jxun-h"]
title: "[BOJ] 21335 Another Eruption with Python"
date: "2026-12-18 09:50:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21335" target="_blank">BOJ 21335 Another Eruption</a>

<br>

### 💡 조건

1.  화산 가스가 퍼진 **원형 구역의 넓이 a** (1 ≤ a ≤ 10¹⁸)가 주어진다.

2.  이 구역을 둘러싸는 데 필요한 테이프의 길이(**원의 둘레**)를 출력한다.

3.  절대 또는 상대 오차 10⁻⁶ 이하까지 허용된다.

4.  **수학, 기하학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
50
```

#### 실행결과 1

```py
25.0662827
```

#### 예제 2

```py
1234
```

#### 실행결과 2

```py
124.5267093
```

<br>

### ⌨️ 문제 풀이

1.  원의 넓이가 `a = πr²` 이므로 반지름은 `r = sqrt(a / pi)` 가 된다.

2.  둘레는 `2πr` 이므로 `sqrt(a / pi) * 2 * pi` 로 바로 계산할 수 있다.

    ```py
    pi = PI = 3.14159265359
    a = int(stdin.readline())
    print('%.7lf' % (sqrt(a / pi) * 2 * pi))
    ```

3.  상수 `pi` 를 직접 정의해 두고 `math.sqrt` 로 반지름을 구한 뒤 소수점 7자리(`%.7lf`)까지 출력한다.

4.  `math.pi` 를 그대로 가져다 써도 같은 결과를 얻을 수 있다.

<br>

### 🖥 소스 코드

```py
# from sys import stdin
#
#
# def prime_list(n):
#     sieve = [False, False] + [True] * n
#     m = int(n ** 0.5)
#     for i in range(2, m + 1):
#         if sieve[i]:
#             for j in range(i + i, n, i):
#                 sieve[j] = False
#
#     return sieve
#
#
# prime_nums = prime_list(10 ** 6)
#
# for _ in range(int(stdin.readline())):
#     cnt = 0
#     num = int(stdin.readline())
#     for i in range((num // 2) + 1):
#         if prime_nums[i] and prime_nums[num - i]:
#             cnt += 1
#
#     print(cnt)
#
#
#

from sys import stdin
from math import sqrt

pi = PI = 3.14159265359
a = int(stdin.readline())
print('%.7lf' % (sqrt(a / pi) * 2 * pi))
```

<br>

### 💾 느낀점

넓이에서 반지름을 역산해 둘레를 구하는 공식 한 줄로 정리되는 문제였다.
오차 허용 범위가 10⁻⁶이라 소수점 출력 자리수와 원주율 정밀도만 맞춰 주면 충분했다.
