---
author: ["Jxun-h"]
title: "[BOJ] 18005 Even or Odd？ with Python"
date: "2026-12-15 20:04:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18005" target="_blank">BOJ 18005 Even or Odd?</a>

<br>

### 💡 조건

1.  **연속한 양의 정수 n개**의 합이 짝수인지 홀수인지 판정한다.

2.  항상 짝수면 **2**, 항상 홀수면 **1**, 둘 다 가능하면 **0** 을 출력한다.

3.  n은 10억 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
6
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
12
```

#### 실행결과 3

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  연속한 n개의 합은 **첫 수 a에 대해 n·a + n(n-1)/2** 다.

2.  **n이 홀수면** `n·a` 의 홀짝이 a에 따라 바뀌므로 합도 둘 다 가능하다 → 0.

3.  n이 짝수면 `n·a` 는 항상 짝수이므로, **n(n-1)/2 의 홀짝**이 답을 정한다.

    ```py
    elif n // 2 % 2 == 0:
        ans = 2
    else:
        ans = 1
    ```

4.  `n // 2` 가 짝수면 전체가 짝수, 홀수면 홀수다.
    n이 짝수일 때 `n(n-1)/2 = (n/2)(n-1)` 이고 `n-1` 이 홀수이기 때문이다.

5.  n이 10억이어도 나눗셈과 나머지 몇 번이면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
if n % 2 == 1:
    ans = 0
elif n // 2 % 2 == 0:
    ans = 2
else:
    ans = 1

print(ans)
```

<br>

### 💾 느낀점

첫 수를 변수로 두고 식을 세우면 홀짝이 어디에서 갈리는지 바로 보인다.
"둘 다 가능"이라는 세 번째 답이 있어서, n이 홀수인 경우를 먼저 분리하는 것이 깔끔했다.
