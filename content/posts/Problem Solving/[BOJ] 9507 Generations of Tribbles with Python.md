---
author: ["Jxun-h"]
title: "[BOJ] 9507 Generations of Tribbles with Python"
date: "2026-12-07 08:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9507" target="_blank">BOJ 9507 Generations of Tribbles</a>

<br>

### 💡 조건

1.  꿍만의 피보나치 함수 `koong(n)` 은 아래와 같이 정의된다.

    ```text
    n < 2 : 1
    n = 2 : 2
    n = 3 : 4
    n > 3 : koong(n-1) + koong(n-2) + koong(n-3) + koong(n-4)
    ```

2.  주어진 n에 대해 **꿍 피보나치 값**을 구하는 문제.

3.  첫 줄에 테스트 케이스의 개수 t(0 < t < 69)가 주어지고, 다음 t줄에 n(0 ≤ n ≤ 67)이 주어진다.

4.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
8
6
7
8
9
10
11
12
13
```

#### 실행결과

```py
29
56
108
208
401
773
1490
2872
```

<br>

### ⌨️ 문제 풀이

1.  정의를 그대로 재귀로 옮기면 **한 번 호출에 네 번씩 갈라지기 때문에** n이 67이면 끝나지 않는다.  
    앞에서부터 한 번만 채워 올라가면 된다.

2.  바닥값은 정의에 적힌 네 개다.  
    `n`이 0과 1일 때 모두 1이므로 `[1, 1, 2, 4]` 로 시작한다.

3.  그 다음부터는 **바로 앞 네 개를 더하면** 된다.  
    리스트 끝에서부터 네 개를 꺼내면 인덱스를 따로 계산하지 않아도 된다.

    ```py
    dp.append(dp[-1] + dp[-2] + dp[-3] + dp[-4])
    ```

4.  n의 최댓값이 67이므로 **70개 정도까지 미리 채워두고** 테스트 케이스마다 꺼내 쓴다.

5.  `koong(67)` 은 20자리가 넘는 큰 수가 되는데, 파이썬은 정수 크기 제한이 없어서 그대로 더하면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

dp = [1, 1, 2, 4]
for i in range(3, 70):
    dp.append(dp[-1] + dp[-2] + dp[-3] + dp[-4])

for _ in range(int(stdin.readline())):
    print(dp[int(stdin.readline())])
```

<br>

### 💾 느낀점

1.  피보나치의 **항 개수만 늘어난 형태**라 점화식만 바꾸면 되는 문제였다.  
    기본형을 한 번 제대로 익혀두면 변형은 금방 적응되는 것 같다.

2.  `dp[-1]` 부터 `dp[-4]` 까지로 끝 네 개를 꺼내는 방식이 인덱스 실수를 줄여줬다.

3.  바닥값에서 `n < 2` 가 전부 1이라는 걸 놓치면 한 칸이 어긋난다.  
    정의를 그대로 리스트로 옮겨 적는 게 제일 안전했다.
