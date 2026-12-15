---
author: ["Jxun-h"]
title: "[BOJ] 1929 소수 구하기 with Python"
date: "2026-12-15 20:10:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "소수 판정", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1929" target="_blank">BOJ 1929 소수 구하기</a>

<br>

### 💡 조건

1.  **M 이상 N 이하의 소수**를 모두 출력한다.

2.  한 줄에 하나씩 증가하는 순서로 출력한다.

3.  M, N은 1,000,000 이하다.

4.  **수학, 소수 판정 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 16
```

#### 실행결과 1

```py
3
5
7
11
13
```

<br>

### ⌨️ 문제 풀이

1.  수 하나가 소수인지는 **제곱근까지만** 나눠 보면 알 수 있다.
    약수가 있다면 제곱근보다 작은 것이 반드시 있기 때문이다.

    ```py
    for y in range(2, int(sq(x))+1):
        if x % y == 0:
            chk = False
    ```

2.  2를 뺀 짝수는 모두 소수가 아니므로 **미리 걸러** 확인할 수를 절반으로 줄였다.

    ```py
    arr = [x for x in range(m, n+1) if (x % 2 != 0 or x == 2) and x != 1]
    ```

3.  1은 소수가 아니므로 함께 제외한다.

4.  범위 전체의 소수를 구할 때는 **에라토스테네스의 체**가 더 빠르다.
    수마다 나눠 보는 대신 배수를 한 번에 지우기 때문이다.

5.  이 문제는 범위가 100만이라 제곱근 판정으로도 통과한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import sqrt as sq
ipt = stdin.readline

m, n = ipt().split()
m, n = int(m), int(n)

arr = [x for x in range(m, n+1) if (x % 2 != 0 or x == 2) and x != 1]
result_arr = []

for x in arr:
    chk = True
    for y in range(2, int(sq(x))+1):
        if x % y == 0:
            chk = False
            break
    if chk:
        print(x)
```

<br>

### 💾 느낀점

소수 판정을 제곱근까지만 하는 이유를 설명할 수 있으면 절반은 끝난 문제였다.
범위 전체를 구할 때는 체가 더 어울리는데, 수마다 판정하는 방식도 100만에서는 통했다.
