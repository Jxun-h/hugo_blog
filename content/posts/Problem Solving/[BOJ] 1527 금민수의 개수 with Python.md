---
author: ["Jxun-h"]
title: "[BOJ] 1527 금민수의 개수 with Python"
date: "2026-12-15 21:23:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "재귀", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1527" target="_blank">BOJ 1527 금민수의 개수</a>

<br>

### 💡 조건

1.  **4와 7로만 이루어진 수**를 금민수라고 한다.

2.  A 이상 B 이하의 자연수 중 금민수의 개수를 출력한다.

3.  A, B는 10억 이하다.

4.  **브루트포스, 재귀 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 10
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
11 20
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
74 77
```

#### 실행결과 3

```py
2
```

#### 예제 4

```py
1000000 5000000
```

#### 실행결과 4

```py
64
```

<br>

### ⌨️ 문제 풀이

1.  A부터 B까지 모두 확인하면 10억 번이라 끝나지 않는다.

2.  대신 **금민수를 직접 만들어** 범위에 들어가는지 확인한다.
    자릿수마다 각 자리에 4나 7을 넣는 경우를 재귀로 생성했다.

    ```py
    for i in ['4', '7']:
        solve(length, nums + [i])
    ```

3.  10억은 열 자리이므로 금민수는 **최대 2^10개 정도**밖에 없다. 전부 만들어도 금방이다.

4.  자릿수 범위는 A의 자릿수부터 B의 자릿수까지만 보면 된다.

5.  만든 수가 A 이상 B 이하인지 확인해 센다.

6.  `itertools.product('47', repeat=길이)` 로도 같은 수들을 만들 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6)

l, h = map(int, stdin.readline().split())
s = []
answer = 0


def solve(length, nums):
    if length == len(nums):
        res = int(''.join(nums))
        if l <= res <= h:
            global answer
            answer += 1

        return

    for i in ['4', '7']:
        solve(length, nums + [i])


for i in range(len(str(l)), len(str(h)) + 1):
    solve(i, s)

print(answer)
```

<br>

### 💾 느낀점

범위를 훑는 대신 조건을 만족하는 수를 직접 만드는 쪽으로 뒤집는 것이 이 문제의 전부였다.
개수가 1,000개 남짓이라는 것을 먼저 가늠하고 나니 완전 탐색을 마음 놓고 쓸 수 있었다.
