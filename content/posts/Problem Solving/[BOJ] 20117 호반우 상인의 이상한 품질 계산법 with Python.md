---
author: ["Jxun-h"]
title: "[BOJ] 20117 호반우 상인의 이상한 품질 계산법 with Python"
date: "2026-12-08 19:49:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20117" target="_blank">BOJ 20117 호반우 상인의 이상한 품질 계산법</a>

<br>

### 💡 조건

1.  호반우 N개를 **묶음(부분집합)** 으로 나눠 판다. 하나씩 팔아도 된다.

2.  묶음의 가격은 **중앙값 × 묶음 크기**다.
    크기가 짝수면 정렬했을 때 (크기 / 2 + 1)번째가 중앙값이고, 홀수면 ((크기 + 1) / 2)번째다.

3.  모든 호반우를 팔았을 때 얻을 수 있는 **최대 이익**을 출력한다.

4.  N은 100,000 이하이고 품질은 1,000 이하이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
4 2 8 9
```

#### 실행결과 1

```py
34
```

<br>

### ⌨️ 문제 풀이

1.  짝수 묶음에서는 중앙값이 **위쪽**에 잡힌다.
    그래서 큰 값 하나에 작은 값 하나를 붙여 팔면, **작은 값도 큰 값으로 팔린다.**

2.  정렬해 두고 큰 쪽부터 짝을 지으면 **위쪽 절반을 각각 두 번씩** 받게 된다.
    홀수면 가운데 하나가 남아 한 번만 받는다.

    ```py
    while l < r:
        temp += ho_ban_woo[r] * 2
        l += 1
        r -= 1
    ```

3.  한편 **전부 한 묶음으로 파는 경우**(중앙값 × N)가 더 나을 수도 있다.
    품질이 고르게 큰 경우가 그렇다.

4.  그래서 두 값을 모두 구해 큰 쪽을 출력한다.

    ```py
    ans = max(ans, temp)
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
ho_ban_woo = list(map(int, stdin.readline().split()))
ho_ban_woo.sort()

mid = n // 2
ans = ho_ban_woo[mid] * n

l, r = 0, n - 1
temp = 0

if n % 2 == 0:
    while l < r:
        temp += ho_ban_woo[r] * 2
        l += 1
        r -= 1

elif n % 2 != 0:
    for _ in range(n // 2):
        temp += ho_ban_woo[r] * 2
        l += 1
        r -= 1
    temp += ho_ban_woo[n // 2]

ans = max(ans, temp)
print(ans)
```

<br>

### 💾 느낀점

중앙값을 짝수에서 위쪽으로 잡는다는 규칙 하나가 전략을 통째로 정해 주는 문제였다.
"작은 것을 큰 것에 얹어 판다"는 그림이 떠오르고 나니 정렬만 남았다.
