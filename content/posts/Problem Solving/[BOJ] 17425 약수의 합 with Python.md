---
author: ["Jxun-h"]
title: "[BOJ] 17425 약수의 합 with Python"
date: "2026-12-15 19:58:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17425" target="_blank">BOJ 17425 약수의 합</a>

<br>

### 💡 조건

1.  f(A)는 **A의 모든 약수의 합**이고, g(x)는 **1부터 x까지의 f값을 모두 더한 값**이다.

2.  N이 주어질 때 g(N)을 출력한다.

3.  테스트 케이스는 100,000개, N은 1,000,000 이하다.

4.  **수학, 누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1
2
10
70
10000
```

#### 실행결과 1

```py
1
4
87
4065
82256014
```

<br>

### ⌨️ 문제 풀이

1.  질의가 10만 개라 **미리 모든 답을 구해 두고** 꺼내 써야 한다.

2.  약수의 합은 **거꾸로 세면** 빠르다.
    각 수 i는 자신의 배수들의 약수이므로, 배수마다 i를 더해 주면 된다.

    ```py
    for i in range(2, MAX+1):
        j = 1
        while i*j <= MAX:
            dp[i*j] += i
            j += 1
    ```

3.  이 방식은 에라토스테네스의 체와 같은 구조라, 전체 작업량이 **N log N** 수준이다.

4.  그렇게 구한 f값을 앞에서부터 더해 **누적 합** 배열을 만든다.

    ```py
    s[i] = s[i-1] + dp[i]
    ```

5.  질의마다 배열을 한 번 읽으면 끝난다.

6.  1은 모든 수의 약수이므로 배열을 1로 채워 두고 2부터 더하기 시작했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

MAX = int(1e6)
dp = [1]*(MAX+1)
s = [0]*(MAX+1)

for i in range(2, MAX+1):
    j=1
    while i*j <= MAX:
        dp[i*j] += i
        j += 1

for i in range(1, MAX+1):
    s[i] = s[i-1] + dp[i]

for _ in range(int(stdin.readline())):
    print(s[int(stdin.readline())])
```

<br>

### 💾 느낀점

각 수마다 약수를 찾으면 늦고, 배수를 돌며 더하면 빠르다는 뒤집기가 이 문제의 핵심이었다.
질의가 많은 문제는 "미리 계산해 두고 꺼내 쓰기"가 거의 항상 정답이라는 것도 다시 확인했다.
