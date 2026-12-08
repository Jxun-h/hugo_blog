---
author: ["Jxun-h"]
title: "[BOJ] 5710 전기 요금 with Python"
date: "2026-12-08 09:42:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "이분 탐색", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5710" target="_blank">BOJ 5710 전기 요금</a>

<br>

### 💡 조건

1.  전기 요금은 사용량 구간별로 다르다.  
    **1~100Wh 는 2원, 101~10000Wh 는 3원, 10001~1000000Wh 는 5원, 그보다 크면 7원**이다.

2.  예를 들어 10123Wh 의 요금은 `2×100 + 3×9900 + 5×123 = 30515원` 이다.

3.  전기 회사는 사용량 대신 두 숫자 **A와 B** 를 알려준다.

4.  **A** 는 이웃의 사용량과 자신의 사용량을 **합쳤을 때 내야 하는 요금**이다.

5.  **B** 는 이웃의 전기 요금과 자신의 요금의 **차이(절댓값)** 다.

6.  입력은 여러 테스트 케이스로 이루어지며 마지막 줄에 **0이 두 개** 주어진다.  
    항상 정답이 유일한 경우만 주어진다.

7.  각 테스트 케이스에 대해 **상근이가 내야 하는 요금**을 출력한다.

8.  **이분 탐색, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1100 300
35515 27615
0 0
```

#### 실행결과 1

```py
350
2900
```

<br>

### ⌨️ 문제 풀이

1.  요금과 사용량은 **일대일로 대응**되므로 서로 변환할 수 있다.  
    두 함수를 먼저 만들어 둔다.

2.  `cost_wh(a)` 는 **사용량 → 요금**이다. 구간별 단가를 누적해 계산한다.

    ```py
    if cost[1] > a:
        return 200 + (a - cost[0]) * 3
    ```

3.  `wh_cost(wh)` 는 그 반대로 **요금 → 사용량**이다. 구간 경계 요금을 미리 계산해 두고 비교한다.

    ```py
    watt_cost = [100 * 2, 100 * 2 + 9900 * 3, 100 * 2 + 9900 * 3 + 990000 * 5]
    ```

4.  먼저 A로부터 **두 사람의 사용량 합 `wh`** 를 구한다.

5.  이제 그 합을 두 몫으로 나누는데, **한쪽 사용량을 `mid` 로 두고 이분 탐색**한다.

    ```py
    mid_wh = (l + r) // 2
    other_wh = wh - mid_wh
    diff = cost_wh(mid_wh) - cost_wh(other_wh)
    ```

6.  `mid_wh` 가 커질수록 두 요금의 차이도 커진다. 이 **단조성** 덕분에 이분 탐색이 성립한다.

7.  차이가 B보다 작으면 더 벌려야 하므로 `l` 을 올리고, 크면 `r` 을 내린다.

8.  정확히 B가 되면 **두 사용량 중 작은 쪽의 요금**을 출력한다.  
    문제가 "상근이가 내야 하는 요금"을 묻고 답이 유일하다고 했으므로 작은 쪽이다.

9.  `a == b == 0` 이면 입력의 끝이라 반복을 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

cost = [100, 10000, 1000000]
watt_cost = [100 * 2, 100 * 2 + 9900 * 3, 100 * 2 + 9900 * 3 + 990000 * 5]


def wh_cost(wh):
    if wh <= watt_cost[0]:
        return wh // 2

    if wh <= watt_cost[1]:
        return 100 + (wh - watt_cost[0]) // 3

    if wh <= watt_cost[2]:
        return 10000 + (wh - watt_cost[1]) // 5

    return 1000000 + (wh - watt_cost[2]) // 7


def cost_wh(a):
    if cost[0] > a:
        return a * 2

    if cost[1] > a:
        return 200 + (a - cost[0]) * 3

    if cost[2] > a:
        return 200 + 9900 * 3 + (a - cost[1]) * 5

    return 200 + 9900 * 3 + 990000 * 5 + (a - cost[2]) * 7


while 1:
    a, b = map(int, stdin.readline().split())
    if a == b == 0:
        break

    wh = wh_cost(a)

    l, r = 0, wh

    while l <= r:
        mid_wh = (l + r) // 2
        other_wh = wh - mid_wh

        diff = cost_wh(mid_wh) - cost_wh(other_wh)

        if diff < b:
            l = mid_wh + 1

        elif diff > b:
            r = mid_wh - 1

        else:
            print(cost_wh(min(mid_wh, other_wh)))
            break
```

<br>

### 💾 느낀점

1.  **요금과 사용량을 오가는 두 함수를 먼저 만드는 것**이 이 문제의 절반이었다.  
    구간별 단가를 누적해 두면 둘 다 조건문 몇 줄로 끝난다.

2.  "한쪽 사용량을 늘리면 요금 차이도 커진다"는 단조성을 확인하고 나서야 이분 탐색을 쓸 수 있었다.  
    두 사람의 합이 고정이라 성립하는 성질이다.

3.  구간 경계 요금 `watt_cost` 를 상수로 미리 적어 둔 게 코드를 많이 줄여 줬다.  
    매번 계산했으면 지저분했을 것이다.

4.  답이 항상 유일하다는 조건이 없었으면 "작은 쪽"을 고르는 근거가 약했을 것 같다.
