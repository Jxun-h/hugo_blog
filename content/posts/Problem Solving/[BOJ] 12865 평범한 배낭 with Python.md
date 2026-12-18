---
author: ["Jxun-h"]
title: "[BOJ] 12865 평범한 배낭 with Python"
date: "2026-12-18 11:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다이나믹 프로그래밍", "배낭 문제", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12865" target="_blank">BOJ 12865 평범한 배낭</a>

<br>

### 💡 조건

1.  물품의 수 **N** (1 ≤ N ≤ 100)과 배낭이 버틸 수 있는 최대 무게 **K** (1 ≤ K ≤ 100,000)가 주어진다.

2.  각 물건은 무게 **W**와 가치 **V**를 가지며, 한 번씩만 선택할 수 있다.

3.  무게 합이 **K 이하**가 되도록 물건을 담을 때 얻을 수 있는 **가치 합의 최댓값**을 출력한다.

4.  **다이나믹 프로그래밍, 배낭 문제 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 7
6 13
4 8
3 6
5 12
```

#### 실행결과 1

```py
14
```

<br>

### ⌨️ 문제 풀이

1.  1차원 배열 `dp = [0] * (k + 1)` 을 두어 `dp[j]` 에 **무게 `j` 이하로 담을 수 있는 최대 가치**를 저장한다.

2.  각 물건 `(w, v)` 를 읽을 때마다 무게 `j` 를 **`k` 에서 `w` 까지 역순**으로 돌며 `dp[j] = max(dp[j], dp[j - w] + v)` 로 갱신한다.  
    역순으로 순회해야 같은 물건이 한 번 이상 중복 선택되는 것을 막을 수 있다.

    ```py
    for _ in range(n):
        w, v = map(int, stdin.readline().split())

        for j in range(k, w - 1, -1):
            dp[j] = max(dp[j], dp[j - w] + v)
    ```

3.  모든 물건을 처리한 뒤 `dp[k]` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, k = map(int, stdin.readline().split())
dp = [0] * (k + 1)

for _ in range(n):
    w, v = map(int, stdin.readline().split())

    for j in range(k, w - 1, -1):
        dp[j] = max(dp[j], dp[j - w] + v)

print(dp[k])
```

<br>

### 💾 느낀점

0-1 배낭의 가장 기본적인 형태를 1차원 DP 배열과 역순 순회로 압축해 구현했다.
2차원 테이블 대신 `dp` 한 줄로 메모리와 코드 길이를 모두 줄일 수 있어 깔끔했다.
