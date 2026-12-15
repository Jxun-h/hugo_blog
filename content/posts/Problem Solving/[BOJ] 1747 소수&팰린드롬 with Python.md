---
author: ["Jxun-h"]
title: "[BOJ] 1747 소수&팰린드롬 with Python"
date: "2026-12-15 20:04:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1747" target="_blank">BOJ 1747 소수&팰린드롬</a>

<br>

### 💡 조건

1.  N보다 크거나 같으면서 **소수이면서 팰린드롬**인 가장 작은 수를 구한다.

2.  팰린드롬은 숫자 순서를 뒤집어도 같은 수다.

3.  N은 1,000,000 이하다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
31
```

#### 실행결과 1

```py
101
```

<br>

### ⌨️ 문제 풀이

1.  **에라토스테네스의 체**로 소수를 미리 걸러 둔다.
    배열 크기를 100만보다 넉넉하게 잡아야 답이 범위 밖으로 나가도 찾을 수 있다.

2.  N이 1,000,000이면 답은 **1,003,001** 이므로 그보다 크게 잡아야 한다.
    제출한 코드가 `10**6 + 3002` 로 둔 이유다.

3.  N부터 하나씩 올라가며 **소수이고 팰린드롬인지** 확인한다.

    ```py
    temp = list(str(i))
    temp.reverse()
    if temp == list(str(i)):
    ```

4.  팰린드롬 확인은 문자열을 뒤집어 비교하면 된다. `s == s[::-1]` 로도 같다.

5.  두 조건 중 **소수 판정을 먼저** 걸러야 확인할 수가 크게 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

prime = [True for _ in range(10 ** 6 + 3002)]
n = int(stdin.readline())
prime[1] = False


def is_prime(n):
    for i in range(2, n):

        if prime[i]:
            idx = 2
            while i * idx < 10 ** 6 + 3002:
                prime[i * idx] = False
                idx += 1


is_prime(n)
for i in range(n, 10 ** 6 + 3002):
    if prime[i] is True:
        temp = list(str(i))
        temp.reverse()
        if temp == list(str(i)):
            print(i)
            break
```

<br>

### 💾 느낀점

답이 입력 범위를 넘어갈 수 있다는 점이 이 문제의 유일한 함정이었다.
배열 크기를 얼마로 잡아야 하는지는 최악의 입력(1,000,000)을 직접 넣어 보고 정해야 했다.
