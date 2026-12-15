---
author: ["Jxun-h"]
title: "[BOJ] 1837 암호제작 with Python"
date: "2026-12-15 20:10:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1837" target="_blank">BOJ 1837 암호제작</a>

<br>

### 💡 조건

1.  비밀 키는 **두 소수의 곱 P**다.

2.  두 소수 중 하나라도 **K보다 작으면** 좋지 않은 암호다.

3.  좋으면 `GOOD`, 아니면 `BAD`와 함께 **작은 소인수**를 출력한다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
143 10
```

#### 실행결과 1

```py
GOOD
```

#### 예제 2

```py
77 12
```

#### 실행결과 2

```py
BAD 7
```

<br>

### ⌨️ 문제 풀이

1.  K보다 작은 소수로 **나누어떨어지는지만** 확인하면 된다.
    나누어떨어지면 그 소수가 두 소인수 중 하나다.

2.  그래서 **K 미만의 소수를 에라토스테네스의 체로** 먼저 모았다.

    ```py
    for x in range(2, mm + 1):
        if arr[x]:
            for y in range(x + x, num, x):
                arr[y] = False
    ```

3.  모은 소수로 차례로 나눠 보고, 나누어떨어지면 거기서 멈춘다.
    작은 소수부터 보므로 **처음 걸린 것이 더 작은 소인수**다.

4.  하나도 걸리지 않으면 두 소인수 모두 K 이상이므로 `GOOD` 이다.

5.  P 자체는 매우 클 수 있지만 **K 미만의 소수만** 보면 되므로 작업량은 K에 달려 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

p, k = map(int, stdin.readline().rstrip().split())


# 에라토스테네스의 체
def get_prime_arr(num):
    arr = [True] * num
    mm = int(num ** 0.5)

    for x in range(2, mm + 1):
        if arr[x]:
            for y in range(x + x, num, x):
                arr[y] = False

    return [i for i in range(2, num) if arr[i] == True]


p_ar = get_prime_arr(k)
x, y = 0, 0

for step in p_ar:
    if p % step == 0:
        x = step
        y = p // step
        break

if x == y == 0:
    print('GOOD')

else:
    print('BAD {}'.format(min([x, y])))
```

<br>

### 💾 느낀점

P를 소인수분해하려 하면 큰일이지만, K 미만의 소수만 확인하면 된다는 조건이 문제를 작게 만든다.
"무엇을 확인하지 않아도 되는가"를 먼저 정리하는 것이 이런 문제의 요령인 것 같다.
