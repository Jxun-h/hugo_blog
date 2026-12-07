---
author: ["Jxun-h"]
title: "[BOJ] 9251 LCS with Python"
date: "2026-12-07 08:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9251" target="_blank">BOJ 9251 LCS</a>

<br>

### 💡 조건

1.  LCS(Longest Common Subsequence, 최장 공통 부분 수열) 문제는  
    **두 수열이 주어졌을 때 모두의 부분 수열이 되는 수열 중 가장 긴 것**을 찾는 문제이다.

2.  예를 들어 ACAYKP 와 CAPCAK 의 LCS 는 ACAK 가 된다.

3.  두 문자열이 주어졌을 때 **LCS 의 길이**를 출력하는 문제.

4.  문자열은 알파벳 대문자로만 이루어져 있으며 최대 1000글자이다.

5.  **DP, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
ACAYKP
CAPCAK
```

#### 실행결과

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  부분 수열은 **연속일 필요가 없다.** 중간을 건너뛰어도 되기 때문에  
    [5582번 공통 부분 문자열](/posts/problem-solving/boj-5582-%EA%B3%B5%ED%86%B5-%EB%B6%80%EB%B6%84-%EB%AC%B8%EC%9E%90%EC%97%B4-with-python/)과는 점화식이 다르다.

2.  `dp[i][j]` 를 **두 번째 문자열의 앞 i글자와 첫 번째 문자열의 앞 j글자의 LCS 길이**로 둔다.

3.  두 글자가 같으면 **왼쪽 위 대각선 값에 1을 더한다.** 그 글자를 LCS 에 포함시키는 것이다.

    ```py
    if s1[j-1] == s2[i-1]:
        dp[i][j] = dp[i-1][j-1] + 1
    ```

4.  두 글자가 다르면 **왼쪽과 위 중 큰 값을 가져온다.**  
    둘 중 한 글자를 포기하는 것이고, 어느 쪽을 포기하는 게 유리한지는 값이 알려준다.

    ```py
    else:
        dp[i][j] = max(dp[i][j-1], dp[i-1][j])
    ```

5.  이 부분이 5582번과 결정적으로 다르다.  
    **연속이 아니어도 되니까 0으로 끊지 않고 이전 값을 그대로 물려받는다.**

6.  답은 표의 **마지막 칸** `dp[m][n]` 이다.  
    이전 값을 계속 물려받기 때문에 마지막 칸에 항상 전체 최댓값이 들어 있다.

7.  인덱스를 1부터 쓰려고 표를 한 칸씩 크게 잡았다. 문자열이 1000글자라 100만 칸이면 충분하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s1 = list(stdin.readline().rstrip())
s2 = list(stdin.readline().rstrip())
n = len(s1)
m = len(s2)

dp = [[0] * (n + 1) for _ in range(m + 1)]


for i in range(1, m + 1):
    for j in range(1, n + 1):
        if s1[j - 1] == s2[i - 1]:
            dp[i][j] = dp[i - 1][j - 1] + 1
        else:
            dp[i][j] = max(dp[i][j - 1], dp[i - 1][j])

print(dp[m][n])
```

<br>

### 💾 느낀점

1.  **연속이냐 아니냐 한 가지 차이**로 점화식의 else 가 `0` 이 되느냐 `max` 가 되느냐가 갈린다.  
    두 문제를 나란히 풀어보니 그 차이가 확실히 정리됐다.

2.  값을 계속 물려받기 때문에 답이 마지막 칸에 모인다.  
    5582번처럼 최댓값을 따로 들고 다닐 필요가 없다.

3.  두 글자가 다를 때 **왜 둘 중 큰 쪽을 가져와도 되는지**를 한 번 납득하고 나니  
    비슷한 문자열 DP 가 전부 비슷한 모양이라는 게 보였다.
