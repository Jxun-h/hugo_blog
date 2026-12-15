---
author: ["Jxun-h"]
title: "[BOJ] 1011 Fly me to the Alpha Centauri with Python"
date: "2026-12-15 19:00:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1011" target="_blank">BOJ 1011 Fly me to the Alpha Centauri</a>

<br>

### 💡 조건

1.  이전에 k광년을 이동했다면 다음에는 **k-1, k, k+1** 광년만 이동할 수 있다.

2.  처음과 마지막 이동 거리는 반드시 **1광년**이어야 한다.

3.  x에서 y까지 가는 데 필요한 **최소 이동 횟수**를 출력한다.

4.  x < y 이고 둘 다 2^31 미만이다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
0 3
1 5
45 50
```

#### 실행결과 1

```py
3
3
4
```

<br>

### ⌨️ 문제 풀이

1.  이동 거리는 1부터 한 칸씩 늘었다가 다시 1까지 줄어드는 모양이 가장 효율적이다.
    그래서 거리 D를 **1, 2, ..., k, ..., 2, 1** 꼴로 덮는 문제가 된다.

2.  이런 수열의 합은 k까지 올라갔다 내려오면 **k²** 이다.
    그때의 이동 횟수는 **2k - 1** 이다.

3.  그래서 D가 제곱수면 답이 바로 나온다.

    ```py
    if sq_len == int(sq_len):
        print(int(sq_len * 2 - 1))
    ```

4.  제곱수가 아니면 D를 사이에 두는 두 제곱수 사이에 있다.
    `(k-1)²` 과 `k²` 사이를 **절반을 기준으로** 나눠 횟수가 하나 더 드는지 둘 더 드는지 정했다.

    ```py
    mid_len = (pow(i, 2) - pow(i-1, 2) - 1) / 2
    if pow(i - 1, 2) + mid_len >= mv_len:
    ```

5.  제곱근을 구한 뒤 반복으로 i를 찾는 부분은 `math.isqrt` 로 한 번에 구할 수 있다.

6.  D가 커도 제곱근 근처만 보면 되므로 범위가 2^31이어도 금방 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math

ipt = stdin.readline

t = int(ipt().rstrip())

for step in range(t):
    cnt = 2
    x, y = ipt().split()
    x, y = int(x), int(y)
    mv_len = y-x
    sq_len = math.sqrt(mv_len)

    if sq_len != int(sq_len):
        i = 1
        while True:
            if pow(i, 2) > mv_len:
                break
            else: i += 1

        mid_len = (pow(i, 2) - pow(i-1, 2) - 1) / 2

        if pow(i - 1, 2) + mid_len >= mv_len:
            print(int(math.sqrt(pow(i - 1, 2)) * 2 - 1) + 1)
        else:
            print(int(math.sqrt(pow(i - 1, 2)) * 2 - 1) + 2)

    else:
        print(int(sq_len * 2 - 1))
```

<br>

### 💾 느낀점

이동 거리를 1부터 늘렸다 줄이는 모양으로 보면 제곱수와 횟수의 관계가 바로 보인다.
제곱수 사이의 구간을 절반으로 나눠 처리하는 부분은 작은 값들을 직접 적어 보고서야 규칙을 찾았다.
