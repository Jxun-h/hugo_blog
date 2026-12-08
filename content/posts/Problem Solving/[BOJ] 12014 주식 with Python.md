---
author: ["Jxun-h"]
title: "[BOJ] 12014 주식 with Python"
date: "2026-12-08 09:46:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12014" target="_blank">BOJ 12014 주식</a>

<br>

### 💡 조건

1.  앞으로 N일간의 주가를 알고 있다. 주식을 **K번 거래**하려고 한다.

2.  거래는 **날짜가 뒤로 갈수록 주가가 올라가는 순서**로 골라야 한다.  
    즉 **길이 K짜리 증가 부분 수열**이 있는지 묻는 문제다.

3.  첫째 줄에 케이스의 개수 T(2 ≤ T ≤ 100)가 주어진다.

4.  각 테스트 케이스의 첫 줄에 N과 K가 주어진다. (1 ≤ N ≤ 10,000, 1 ≤ K ≤ 10,000)  
    다음 줄에 N일의 주가가 주어지며 1부터 10,000 사이의 정수다.

5.  첫째 줄에 **`Case #T`** 를 출력하고, 둘째 줄에 조건을 만족하면 **1**, 아니면 **0** 을 출력한다.

6.  **이분 탐색, DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
10 6
100 50 70 90 75 87 105 78 110 60
6 3
100 90 80 70 60 50
10 4
8 11 9 7 4 6 12 13 5 10
```

#### 실행결과 1

```py
Case #1
1
Case #2
0
Case #3
1
```

<br>

### ⌨️ 문제 풀이

1.  "날짜 순서대로 주가가 오르는 K개를 고를 수 있나"는 결국 **LIS 길이가 K 이상인가**와 같다.

2.  N이 1만이고 테스트 케이스가 100개라 O(N²) DP 는 1억 번이다.  
    **이분 탐색을 쓰는 O(N log N) LIS** 로 가야 한다.

3.  `dp` 에는 LIS 자체가 아니라 **길이 k인 증가 수열의 마지막 값 중 최솟값**을 담는다.

4.  새 값이 `dp` 의 마지막보다 크면 길이가 늘어난 것이므로 뒤에 붙인다.

    ```py
    if dp[-1] < arr[i]:
        dp.append(arr[i])
    ```

5.  아니면 `bisect_left` 로 들어갈 자리를 찾아 바꿔 끼운다. 길이는 그대로지만 **더 이어 붙이기 좋은 상태**가 된다.

    ```py
    j = bisect_left(dp, arr[i])
    dp[j] = arr[i]
    ```

6.  마지막에 `len(dp)` 가 K 이상인지 보고 1 또는 0을 출력한다.

    ```py
    print(1 if len(dp) >= k else 0)
    ```

7.  출력 형식이 두 줄이다. `Case #T` 를 먼저 찍고 다음 줄에 답을 찍는다.

8.  K가 N보다 클 수도 있는데, 그러면 LIS 가 아무리 길어도 N을 넘지 못하므로 0이 나온다.

9.  엄밀히 증가해야 하므로 `bisect_left` 를 쓴다. 같은 값이 허용되면 `bisect_right` 를 써야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from bisect import bisect_left

for tc in range(1, int(stdin.readline()) + 1):
    n, k = map(int, stdin.readline().split())
    arr = list(map(int, stdin.readline().split()))
    ans1 = 'Case #{}'.format(tc)
    dp = [arr[0]]

    for i in range(1, n):
        if dp[-1] < arr[i]:
            dp.append(arr[i])
        else:
            j = bisect_left(dp, arr[i])
            dp[j] = arr[i]

    print(ans1)
    print(1 if len(dp) >= k else 0)
```

<br>

### 💾 느낀점

1.  **문제를 LIS 로 번역하는 데까지**가 전부였다.  
    "거래"라는 포장을 걷어내면 익숙한 틀이다.

2.  테스트 케이스가 100개라 한 케이스당 비용이 중요했다.  
    O(N²) 였으면 1억 번이라 위험했을 것이다.

3.  `bisect_left` 와 `bisect_right` 중 어느 쪽인지 매번 헷갈린다.  
    "엄밀히 증가면 left, 같아도 되면 right" 라고 정리해 뒀다.

4.  출력 형식에 `Case #T` 가 들어가는 문제는 번호를 1부터 세는지 확인해야 한다.  
    `enumerate` 대신 `range(1, T+1)` 로 돌린 이유가 그것이다.
