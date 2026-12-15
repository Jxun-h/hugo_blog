---
author: ["Jxun-h"]
title: "[BOJ] 1484 다이어트 with Python"
date: "2026-12-15 19:31:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "이분 탐색", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1484" target="_blank">BOJ 1484 다이어트</a>

<br>

### 💡 조건

1.  G는 **현재 몸무게의 제곱에서 기억하던 몸무게의 제곱을 뺀 값**이다.

2.  가능한 현재 몸무게를 **모두 오름차순**으로 출력한다.

3.  둘 다 자연수여야 하고, 없으면 -1을 출력한다.

4.  G는 100,000 이하다.

5.  **수학, 이분 탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15
```

#### 실행결과 1

```py
4
8
```

<br>

### ⌨️ 문제 풀이

1.  현재 몸무게 W와 기억하던 몸무게 M에 대해 **W² - M² = G** 를 만족하는 W를 찾는다.

2.  W를 하나 정하면 M이 커질수록 `W² - M²` 은 **단조롭게 작아진다.**
    그래서 M을 **이분 탐색**으로 찾을 수 있다.

    ```py
    res = p1 - mid ** 2
    if res < g:
        r = mid
    else:
        if res == g:
            ans.append(now_weight)
        l = mid + 1
    ```

3.  W는 적어도 √G보다 커야 하므로 거기서부터 G까지 확인한다.

4.  M은 0보다 커야 하므로 `mid == 0` 이면 멈춘다.

5.  찾은 W들을 정렬해 출력하고, 하나도 없으면 -1을 출력한다.

6.  `G = (W-M)(W+M)` 으로 보고 **G의 약수 쌍**을 훑는 방법이 더 빠르다.
    두 인수의 홀짝이 같아야 W, M이 정수가 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

g = int(stdin.readline())
ans = []

for now_weight in range(int(g ** 0.5), g + 1):
    if now_weight == 0:
        continue

    p1 = now_weight ** 2
    l, r = 0, now_weight

    while l < r:
        mid = (l + r) // 2
        if mid == 0:
            break
            
        res = p1 - mid ** 2
        if res < g:
            r = mid

        else:
            if res == g:
                ans.append(now_weight)
            l = mid + 1

if ans:
    for i in sorted(ans):
        print(i)
else:
    print(-1)
```

<br>

### 💾 느낀점

제곱의 차이라는 조건에서 곱으로 분해하는 쪽을 먼저 떠올렸다면 약수 문제로 바뀌었을 텐데,
단조성을 보고 이분 탐색으로 푼 것도 범위 안에서는 충분히 통했다.
