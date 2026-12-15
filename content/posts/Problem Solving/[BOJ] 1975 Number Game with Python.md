---
author: ["Jxun-h"]
title: "[BOJ] 1975 Number Game with Python"
date: "2026-12-15 20:10:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1975" target="_blank">BOJ 1975 Number Game</a>

<br>

### 💡 조건

1.  N을 **2진법부터 차례로** 모든 진법으로 바꿨을 때,
    **끝에 연속으로 붙는 0의 개수**를 모두 더한다.

2.  그 합을 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
5
10
```

#### 실행결과 1

```py
1
3
```

<br>

### ⌨️ 문제 풀이

1.  b진법에서 끝자리가 0이려면 N이 **b로 나누어떨어져야** 한다.
    그래서 N의 **약수인 밑**만 확인하면 된다.

2.  나누어떨어지면 몫에 대해 다시 확인하며, 0이 몇 개 이어지는지 센다.
    이는 **N이 b로 몇 번 나누어떨어지는지**와 같다.

    ```py
    if n % x == 0:
        arr.append(0)
        return solution(n // x, x, arr)
    ```

3.  제출한 코드는 각 자리를 0과 1로 기록한 뒤 앞에서부터 0의 개수를 센다.
    나눈 횟수를 바로 세도 같은 값이 나온다.

4.  밑이 N보다 크면 N 자체가 한 자리라 0이 붙지 않으므로, **2부터 N까지만** 보면 된다.

5.  재귀로 구현해 밑이 2이고 N이 크면 깊이가 깊어질 수 있다.
    반복문으로 두면 그 걱정이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solution(n, x, arr):
    if n < x:
        arr.append(n)
        return arr

    if n % x == 0:
        arr.append(0)
        return solution(n // x, x, arr)

    else:
        arr.append(1)
        return solution(n // x, x, arr)


def chk_zero(arr, idx, cnt):
    if arr[idx] == 0:
        return chk_zero(arr, idx+1, cnt+1)
    else:
        return cnt


t = int(stdin.readline().rstrip())


for step in range(t):
    n = int(stdin.readline().rstrip())
    idx = 0
    cnt = 0
    for x in range(2, n+1):
        arr = []
        if n % x == 0:
            tmp_arr = (solution(n, x, arr))
            cnt = chk_zero(tmp_arr, idx, cnt)

    print(cnt)
```

<br>

### 💾 느낀점

무한히 많은 진법을 다 볼 수 없으니 "0이 붙는 밑은 약수뿐"이라는 점을 먼저 찾아야 했다.
결국 각 약수로 몇 번 나누어떨어지는지를 세는 문제로 바뀌어, 생각보다 단순해졌다.
