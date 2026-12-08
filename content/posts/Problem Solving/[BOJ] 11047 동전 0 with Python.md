---
author: ["Jxun-h"]
title: "[BOJ] 11047 동전 0 with Python"
date: "2026-12-08 16:34:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11047" target="_blank">BOJ 11047 동전 0</a>

<br>

### 💡 조건

1.  N종류의 동전을 각각 매우 많이 가지고 있다.

2.  동전을 적절히 사용해 **가치의 합을 K**로 만들 때 필요한 동전 개수의 최솟값을 구한다.

3.  N은 10 이하, K는 100,000,000 이하이다.

4.  동전의 가치는 **오름차순**으로 주어지고 A1 = 1이며,
    **Ai는 Ai-1의 배수**이다.

5.  **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 4200
1
5
10
50
100
500
1000
5000
10000
50000
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
10 4790
1
5
10
50
100
500
1000
5000
10000
50000
```

#### 실행결과 2

```py
12
```

<br>

### ⌨️ 문제 풀이

1.  이 문제의 핵심은 **동전이 배수 관계**라는 조건이다.
    덕분에 큰 동전부터 최대한 쓰는 그리디가 그대로 최소 개수가 된다.
    배수 관계가 아니면 그리디가 깨져서 DP로 풀어야 한다.

2.  입력이 오름차순이므로 `reversed` 로 뒤에서부터, 즉 큰 동전부터 돈다.

    ```py
    for coin in reversed(coin_list):
        if k == 0:
            break

        elif coin > k:
            continue

        else:
            cnt += k // coin
            k = k % coin
    ```

3.  동전이 남은 금액보다 크면 넘기고, 쓸 수 있으면 `k // coin` 개를 한 번에 더한 뒤 나머지를 남긴다.

4.  K가 1억이어도 동전 종류가 10개뿐이라 열 번만 돌면 끝난다. 하나씩 빼면 안 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline

arr = ipt().split()
n, k = int(arr[0]), int(arr[1])
coin_list = []
cnt = 0

for x in range(n):
    coin_list.append(int(ipt().rstrip()))

for coin in reversed(coin_list):
    if k == 0:
        break

    elif coin > k:
        continue

    else:
        cnt += k // coin
        k = k % coin

print(cnt)
```

<br>

### 💾 느낀점

A1 = 1이고 배수 관계라는 조건이 그리디를 보장해 주는 문제였다.
조건을 읽을 때 "왜 이런 제한을 걸어 뒀을까"를 먼저 보는 습관이 도움이 된 것 같다.
