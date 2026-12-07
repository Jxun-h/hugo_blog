---
author: ["Jxun-h"]
title: "[BOJ] 1003 피보나치 함수 with Python"
date: "2026-12-07 11:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1003" target="_blank">BOJ 1003 피보나치 함수</a>

<br>

### 💡 조건

1.  아래는 N번째 피보나치 수를 구하는 재귀 함수이다.

    ```py
    def fibonacci(n):
        if n == 0:
            print(0, end='')
            return 0
        elif n == 1:
            print(1, end='')
            return 1
        else:
            return fibonacci(n - 1) + fibonacci(n - 2)
    ```

2.  `fibonacci(3)` 을 호출하면 `1` 은 2번, `0` 은 1번 출력된다.  
    **N이 주어졌을 때 `fibonacci(N)` 을 호출하면 0과 1이 각각 몇 번 출력되는지** 구하는 문제.

3.  첫째 줄에 테스트 케이스의 개수 T가 주어지고, 각 테스트 케이스는 한 줄로 이루어져 있고 N이 주어진다.

4.  N은 40보다 작거나 같은 자연수 또는 0이다.

5.  각 테스트 케이스마다 0이 출력되는 횟수와 1이 출력되는 횟수를 공백으로 구분해서 출력한다.

6.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
0
1
3
```

#### 실행결과 1

```py
1 0
0 1
1 2
```

#### 예제 2

```py
2
6
22
```

#### 실행결과 2

```py
5 8
10946 17711
```

<br>

### ⌨️ 문제 풀이

1.  재귀를 그대로 흉내내면 N이 40일 때 호출이 수억 번으로 늘어나서 시간초과가 난다.  
    우리가 세어야 하는 것은 함수의 반환값이 아니라 **출력 횟수**인데,  
    이 출력 횟수 자체가 피보나치와 똑같은 점화식을 따른다는 것을 이용하면 된다.

2.  `zero[n]` 을 `fibonacci(n)` 이 0을 출력하는 횟수, `one[n]` 을 1을 출력하는 횟수로 둔다.  
    `fibonacci(n)` 은 `fibonacci(n-1)` 과 `fibonacci(n-2)` 를 그대로 호출하기 때문에  
    **두 호출에서 찍힌 횟수를 더한 값이 그대로 `fibonacci(n)` 의 출력 횟수가 된다.**

    ```py
    zero[n] = zero[n-1] + zero[n-2]
    one[n]  = one[n-1]  + one[n-2]
    ```

3.  바닥값만 직접 넣어준다.  
    `fibonacci(0)` 은 0만 출력하므로 `zero[0] = 1`, `one[0] = 0` 이고,  
    `fibonacci(1)` 은 1만 출력하므로 `zero[1] = 0`, `one[1] = 1` 이다.

4.  테스트 케이스마다 새로 계산하면 같은 값을 계속 다시 구하게 된다.  
    입력으로 들어온 N 중 **가장 큰 값까지 한 번만 채워두고**, 질의마다 꺼내 쓰면 된다.

5.  입력이 여러 줄이므로 `stdin.read()` 로 한 번에 읽고, 출력도 `join` 으로 모아서 한 번에 내보낸다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

data = stdin.read().split()
t = int(data[0])
nums = list(map(int, data[1:t + 1]))

limit = max(nums)
zero = [0] * (limit + 1)
one = [0] * (limit + 1)

zero[0] = 1
if limit >= 1:
    one[1] = 1

for i in range(2, limit + 1):
    zero[i] = zero[i - 1] + zero[i - 2]
    one[i] = one[i - 1] + one[i - 2]

print('\n'.join(f'{zero[n]} {one[n]}' for n in nums))
```

<br>

### 💾 느낀점

1.  재귀 호출을 그대로 따라가지 않고 **호출 횟수만 점화식으로 바꿔서** 푸는 문제였다.  
    구하려는 대상이 바뀌어도 점화식의 모양은 원래 함수의 구조를 그대로 따라간다는 걸 알 수 있었다.

2.  배열을 `limit + 1` 크기로 잡기 때문에 N이 0만 들어오는 입력에서는 `one[1]` 이 범위를 벗어난다.  
    바닥값을 넣을 때 `limit >= 1` 인지 확인해야 하는데, 예제만 보고 짜면 놓치기 쉬운 부분인 것 같다.

3.  `one[n]` 은 사실 n번째 피보나치 수와 같고 `zero[n]` 은 n-1번째 피보나치 수와 같아서 배열 하나로도 풀 수 있지만,  
    문제에서 말한 정의를 그대로 옮긴 쪽이 읽기 편해서 두 개로 두었다.
