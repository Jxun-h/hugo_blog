---
author: ["Jxun-h"]
title: "[BOJ] 2581 소수 with Python"
date: "2026-12-15 20:21:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2581" target="_blank">BOJ 2581 소수</a>

<br>

### 💡 조건

1.  M 이상 N 이하의 자연수 중 **소수**를 모두 고른다.

2.  그 **합**과 **최솟값**을 두 줄로 출력한다.

3.  소수가 하나도 없으면 **-1** 만 출력한다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
60
100
```

#### 실행결과 1

```py
620
61
```

#### 예제 2

```py
64
65
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  범위가 10,000 이하라 **에라토스테네스의 체**로 소수를 미리 구해 두었다.

    ```py
    for i in range(2, 10000):
        if is_prime_arr[i]:
            prime.append(i)
            for x in range(start, 10000, i):
                is_prime_arr[x] = False
    ```

2.  체를 돌면서 소수를 리스트에 담아 두면, 뒤에서 범위만 걸러 쓰면 된다.

3.  M 이상 N 이하인 것만 모아 합과 최솟값을 구한다.

4.  모은 것이 없으면 -1을 출력한다. 이때 **최솟값을 출력하지 않는다.**

5.  소수를 오름차순으로 담았으므로 `min` 대신 첫 번째 값을 써도 된다.

<br>

### 🖥 소스 코드

```py
import sys

is_prime_arr = [1 for x in range(1, 10001)]
prime = []


def is_prime():
    for i in range(2, 10000):
        if is_prime_arr[i]:
            prime.append(i)
            start = i + i
            for x in range(start, 10000, i):
                is_prime_arr[x] = False


is_prime()
answer = []
n = int(sys.stdin.readline())
m = int(sys.stdin.readline())

for i in prime:
    if n <= i <= m:
        answer.append(i)

if len(answer) == 0:
    print(-1)
else:
    print(sum(answer))
    print(min(answer))
```

<br>

### 💾 느낀점

범위가 작아 체를 한 번 만들어 두면 나머지는 거르고 더하는 일뿐이었다.
소수가 없을 때 -1만 출력하고 끝내야 한다는 조건을 놓치면 한 줄을 더 찍어 틀린다.
