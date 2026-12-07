---
author: ["Jxun-h"]
title: "[BOJ] 15483 최소 편집 with Python"
date: "2026-12-07 04:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15483" target="_blank">BOJ 15483 최소 편집</a>

<br>

### 💡 조건

1.  두 문자열 A와 B가 주어졌을 때, **A에 연산을 최소 횟수로 수행해 B로 만드는** 문제를 최소 편집 문제라고 한다.

2.  A에 적용할 수 있는 연산은 세 가지다.
    -   **삽입** : A의 한 위치에 문자 하나를 삽입한다
    -   **삭제** : A의 문자 하나를 삭제한다
    -   **교체** : A의 문자 하나를 다른 문자로 교체한다

3.  두 문자열이 주어졌을 때 **최소 편집 횟수**를 구하는 문제.

4.  **DP, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
abc
ab
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
ca
abc
```

#### 실행결과 2

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  `dp[i][j]` 를 **B의 앞 i글자와 A의 앞 j글자를 같게 만드는 최소 편집 횟수**로 둔다.

2.  바닥값은 **한쪽이 빈 문자열일 때**다.  
    빈 문자열에서 i글자를 만들려면 i번 삽입해야 하고, 반대도 마찬가지로 삭제 i번이다.

    ```py
    dp[i][0] = i
    dp[0][j] = j
    ```

3.  두 글자가 같으면 **아무것도 하지 않아도 되므로** 대각선 값을 그대로 가져온다.

    ```py
    if s1[j-1] == s2[i-1]:
        dp[i][j] = dp[i-1][j-1]
    ```

4.  두 글자가 다르면 세 가지 연산 중 가장 적게 드는 쪽을 고르고 1을 더한다.
    -   `dp[i][j-1]` → **삭제** (A의 글자 하나를 버린다)
    -   `dp[i-1][j]` → **삽입** (B의 글자 하나를 끼워 넣는다)
    -   `dp[i-1][j-1]` → **교체** (한 글자를 바꾼다)

    ```py
    dp[i][j] = min(dp[i][j-1], dp[i-1][j], dp[i-1][j-1]) + 1
    ```

5.  답은 두 문자열을 끝까지 다 본 `dp[m][n]` 이다.

6.  `abc` 를 `ab` 로 만들려면 c를 한 번 삭제하면 되므로 1,  
    `ca` 를 `abc` 로 만들려면 세 번 손봐야 해서 3이 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
s1 = list(stdin.readline().strip().rstrip())
s2 = list(stdin.readline().strip().rstrip())
n, m = len(s1), len(s2)

dp = [[0] * (n + 1) for _ in range(m + 1)]

for i in range(1, m + 1):
    dp[i][0] = i

for i in range(1, n + 1):
    dp[0][i] = i

for i in range(1, m + 1):
    for j in range(1, n + 1):
        if s1[j - 1] == s2[i - 1]:
            dp[i][j] = dp[i - 1][j - 1]
        else:
            dp[i][j] = min(dp[i][j - 1], dp[i - 1][j], dp[i - 1][j - 1]) + 1

print(dp[m][n])
```

<br>

### 💾 느낀점

1.  **세 연산이 각각 표의 어느 칸에 대응되는지**만 정리되면 바로 풀리는 문제였다.  
    왼쪽은 삭제, 위는 삽입, 대각선은 교체로 외우기보다 왜 그런지 한 번 따져보니 기억에 남았다.

2.  바닥값을 빈 문자열 기준으로 채우는 게 포인트였다.  
    0으로 두면 삽입과 삭제 비용이 안 세어진다.

3.  [9251번 LCS](/posts/problem-solving/boj-9251-lcs-with-python/)와 표의 모양이 거의 같은데  
    **최대를 구하느냐 최소를 구하느냐**만 다르다는 게 재미있었다.
