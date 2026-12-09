---
author: ["Jxun-h"]
title: "[BOJ] 11332 시간초과 with Python"
date: "2026-12-09 17:05:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11332" target="_blank">BOJ 11332 시간초과</a>

<br>

### 💡 조건

1.  채점 시스템은 1초에 10<sup>8</sup> 가지 동작을 할 수 있다.

2.  테스트 케이스마다 시간 복잡도 S, 입력 최대 범위 N, 테스트 케이스 수 T, 제한시간 L이 주어진다.

3.  S는 `O(N)` · `O(N^2)` · `O(N^3)` · `O(2^N)` · `O(N!)` 다섯 가지 중 하나다.

4.  동작 수가 10<sup>8</sup> × L 을 넘으면 **`TLE!`**, 아니면 **`May Pass.`** 를 출력한다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
O(N) 1000 10 10
O(2^N) 1000 10 10
O(N!) 2 10 10
O(N^3) 1000 1 10
O(N^3) 1001 1 10
```

#### 실행결과 1

```py
May Pass.
TLE!
May Pass.
May Pass.
TLE!
```

<br>

### ⌨️ 문제 풀이

1.  복잡도 문자열에 따라 **동작 수를 직접 계산**해 기준과 비교하면 되는 문제다.

2.  `O(N)` 부터 `O(2^N)` 까지는 식 그대로 계산하고 테스트 케이스 수 T를 곱한다.

    ```py
    if time_complexity == 'O(N)':
        big0 = n * t
    ```

3.  문제가 되는 것은 **`O(N!)`** 이다. N이 100만까지라 팩토리얼을 끝까지 계산하면 수가 감당할 수 없이 커진다.

4.  그래서 팩토리얼은 큰 수부터 하나씩 곱해 가면서 **기준을 넘는 순간 바로 멈추도록** 했다.

    ```py
    for i in range(n, 1, -1):
        big0 *= i
        if big0 > (10 ** 8) * l:
            flag = False
            break
    ```

5.  중간에 멈췄으면 그 자리에서 `TLE!` 를 찍고 다음 케이스로 넘어가고, 끝까지 버텼으면 T를 곱해 마지막 비교를 한다.

6.  나머지 복잡도는 마지막의 공통 비교 한 번으로 판정이 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    data = stdin.readline().rstrip().split()
    time_complexity = data[0]
    n, t, l = map(int, data[1:])
    flag = True

    if time_complexity == 'O(N)':
        big0 = n * t

    elif time_complexity == 'O(N^2)':
        big0 = (n ** 2) * t

    elif time_complexity == 'O(N^3)':
        big0 = (n ** 3) * t

    elif time_complexity == 'O(2^N)':
        big0 = (2 ** n) * t

    else:
        big0 = 1
        for i in range(n, 1, -1):
            big0 *= i
            if big0 > (10 ** 8) * l:
                flag = False
                break
        if flag:
            big0 *= t
        else:
            print('TLE!')
            continue

    if big0 > (10 ** 8) * l:
        print('TLE!')
    else:
        print('May Pass.')
```

<br>

### 💾 느낀점

식을 그대로 옮기면 되는 문제처럼 보였는데, 팩토리얼 하나 때문에 계산을 끊는 장치가 필요했다.
비교 기준을 넘기면 더 볼 것이 없다는 점을 이용해 중간에 빠져나오는 방식이 이 문제의 핵심이었던 것 같다.
