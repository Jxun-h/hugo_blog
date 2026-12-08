---
author: ["Jxun-h"]
title: "[BOJ] 2792 보석 상자 with Python"
date: "2026-12-08 09:36:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "매개 변수 탐색", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2792" target="_blank">BOJ 2792 보석 상자</a>

<br>

### 💡 조건

1.  N명의 아이들에게 **M가지 색상의 보석**을 나눠 주려고 한다.

2.  한 아이에게는 **한 가지 색상의 보석만** 줄 수 있고, **모든 아이가 적어도 하나**를 받아야 한다.

3.  **질투심**은 보석을 가장 많이 가진 아이가 가진 보석의 개수다. 이를 **최소화**한다.

4.  첫째 줄에 아이들의 수 N과 색상의 수 M이 주어진다. (1 ≤ N ≤ 10⁹, 1 ≤ M ≤ 300,000, M ≤ N)

5.  다음 M개 줄에 K번 색상 보석의 개수가 주어진다. 구간 [1, 10⁹] 에 포함되는 양의 정수다.

6.  첫째 줄에 **질투심의 최솟값**을 출력한다.

7.  **이분 탐색, 매개 변수 탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 2
7
4
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
7 5
7
1
7
4
4
```

#### 실행결과 2

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  **"최댓값을 최소로"** 라 매개 변수 탐색이다.  
    "한 아이가 최대 mid 개를 가지도록 나눌 수 있나"를 묻는다.

2.  색상 하나에 보석이 `i` 개 있고 한 아이당 최대 `mid` 개면, **그 색상에는 `ceil(i / mid)` 명**이 필요하다.

    ```py
    for i in jewel:
        temp += math.ceil(i / mid)
    ```

3.  필요한 아이 수의 합이 N 이하면 가능하다. 남는 아이에게는 아무 색이나 하나씩 더 주면 된다.

4.  mid 가 커질수록 필요한 아이 수가 줄어드는 **단조성**이 있어 이분 탐색이 성립한다.

5.  필요한 수가 N보다 많으면 mid 가 너무 작으므로 올린다.

    ```py
    if temp > n:
        l = mid + 1
    else:
        r = mid - 1
        res = min(res, mid)
    ```

6.  가능하면 `res` 에 기록하고 더 작은 값을 찾아본다.

7.  탐색 범위는 1부터 **가장 많은 색상의 보석 개수**까지다. 그보다 크게 가질 이유가 없다.

8.  M이 30만이고 이분 탐색이 30번이라 900만 번이다.

9.  `math.ceil(i / mid)` 는 실수 나눗셈이라 큰 수에서 오차가 날 수 있다.  
    `(i + mid - 1) // mid` 로 쓰면 정수만으로 계산된다.

<br>

### 🖥 소스 코드

```py
import math
from sys import stdin

n, m = map(int, stdin.readline().split())
jewel = []

for _ in range(m):
    jewel.append(int(stdin.readline()))


def solve(l, r):
    res = int(1e11)
    while l <= r:
        temp = 0
        mid = (l + r) // 2
        for i in jewel:
            temp += math.ceil(i / mid)

        if temp > n:
            l = mid + 1
        else:
            r = mid - 1
            res = min(res, mid)

    return res


print(solve(1, max(jewel)))
```

<br>

### 💾 느낀점

1.  매개 변수 탐색의 전형인데 **"필요한 아이 수"를 세는 함수**를 떠올리는 게 한 단계 있었다.  
    보석 기준이 아니라 아이 기준으로 세야 한다.

2.  남는 아이를 어떻게 처리할지 고민했는데, 아무에게나 하나씩 더 줘도 최댓값이 늘지 않아서 신경 쓸 필요가 없었다.

3.  `math.ceil` 을 실수 나눗셈에 쓴 게 조금 걸린다.  
    값이 10억까지라 아슬아슬한데, 통과는 했다. 정수 나눗셈으로 바꾸는 게 안전하다.

4.  N이 10억이라는 숫자에 겁먹었는데, 실제로 도는 건 M=30만뿐이었다.  
    큰 숫자가 꼭 탐색 범위를 의미하지는 않는다.
