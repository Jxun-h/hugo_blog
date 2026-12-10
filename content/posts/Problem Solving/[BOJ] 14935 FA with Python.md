---
author: ["Jxun-h"]
title: "[BOJ] 14935 FA with Python"
date: "2026-12-10 09:18:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14935" target="_blank">BOJ 14935 FA</a>

<br>

### 💡 조건

1.  함수 F(x)는 x의 **첫 자리 숫자와 자릿수를 곱한 값**을 돌려준다. (예: F(932) = 9 × 3 = 27)

2.  결과에 다시 F를 적용하는 일을 반복한다.

3.  어느 시점부터 **같은 수가 계속 나오면** x를 FA수라고 한다.

4.  FA수면 `FA`, 아니면 `NFA` 를 출력한다. (0 ≤ x ≤ 10<sup>100</sup>)

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
932
```

#### 실행결과 1

```py
FA
```

<br>

### ⌨️ 문제 풀이

1.  x가 10<sup>100</sup> 까지라 수로 받으면 자릿수를 세기 번거롭다. **문자열로 받으면** 첫 자리와 길이를 바로 알 수 있다.

2.  첫 변환은 입력 문자열에서 바로 구한다.

    ```py
    x = list(stdin.readline().rstrip())
    n = str(int(x[0]) * len(x))
    ```

3.  그 뒤로는 같은 계산을 반복하면서, **결과가 자기 자신과 같아지는 순간**을 찾는다.

    ```py
    chk_fa = int(n[0]) * len(n)
    if n == str(chk_fa):
        print('FA')
    ```

4.  값이 더 이상 변하지 않으면 그 뒤로도 계속 같은 수가 나오므로 FA 조건을 만족한다.

5.  한 번 변환하면 값이 크게 줄어들어 한 자리나 두 자리로 금방 내려가고, 거기서 고정된다.

6.  그래서 제출한 코드에는 `NFA` 를 출력하는 경로를 따로 두지 않았다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

x = list(stdin.readline().rstrip())
n = str(int(x[0]) * len(x))

while True:
    chk_fa = int(n[0]) * len(n)
    if n == str(chk_fa):
        print('FA')
        break
    else:
        n = str(chk_fa)
```

<br>

### 💾 느낀점

큰 수를 다루는 문제처럼 보이지만 자릿수와 첫 자리만 쓰기 때문에 문자열로 받으면 크기가 문제되지 않았다.
변환을 한 번만 거치면 값이 급격히 작아진다는 점을 확인하고 나서 반복의 끝을 걱정하지 않게 됐다.
