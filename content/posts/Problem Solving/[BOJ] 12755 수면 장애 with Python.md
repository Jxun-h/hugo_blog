---
author: ["Jxun-h"]
title: "[BOJ] 12755 수면 장애 with Python"
date: "2026-12-09 17:20:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12755" target="_blank">BOJ 12755 수면 장애</a>

<br>

### 💡 조건

1.  1부터 숫자를 쭉 이어 붙인 `12345678910111213...` 이라는 숫자열이 있다.

2.  이 숫자열의 **N번째 숫자**를 출력한다. (1 ≤ N ≤ 100,000,000)

3.  답은 0~9 중 한 숫자다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  N이 1억까지라 숫자열을 실제로 만들 수는 없다. **자릿수 단위로 건너뛰며** 위치를 좁혀야 한다.

2.  자릿수가 `l` 인 수는 `9 × 10^(l-1)` 개 있고, 차지하는 길이는 거기에 `l` 을 곱한 값이다.

3.  그 구간을 통째로 N에서 빼 가며 **N이 속한 자릿수 `l`** 을 찾는다.

    ```py
    while 1:
        if idx * 9 * l < n:
            n -= idx * 9 * l
            idx *= 10
            l += 1
        else:
            break
    ```

4.  구간이 정해지면 남은 N을 `l` 로 나눠 **몇 번째 수인지**와 **그 수의 몇 번째 자리인지**를 구한다.

    ```py
    temp_a, temp_b = n // l, n % l
    idx += temp_a
    ```

5.  나머지가 0이면 바로 **앞 수의 마지막 자리**이고, 아니면 현재 수의 `temp_b` 번째 자리다.

6.  `idx` 는 각 자릿수 구간이 시작하는 수(1, 10, 100, ...)로 함께 갱신해 두었기 때문에, 몇 번째인지만 더하면 실제 수가 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
l, idx, s = 1, 1, ''
while 1:
    if idx * 9 * l < n:
        n -= idx * 9 * l
        idx *= 10
        l += 1
    else:
        break


temp_a, temp_b = n // l, n % l

idx += temp_a

if temp_b == 0:
    print(str(idx - 1)[-1])
else:
    print(str(idx)[temp_b - 1])
```

<br>

### 💾 느낀점

숫자열을 만들지 않고 자릿수 구간을 건너뛰는 방식이 이 문제의 전부였다.
나머지가 0일 때 앞 수의 끝자리가 된다는 경계 처리를 예제로 확인하고 나서야 확신이 섰다.
