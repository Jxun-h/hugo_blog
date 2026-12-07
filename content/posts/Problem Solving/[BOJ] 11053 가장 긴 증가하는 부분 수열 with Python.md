---
author: ["Jxun-h"]
title: "[BOJ] 11053 가장 긴 증가하는 부분 수열 with Python"
date: "2026-12-07 07:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11053" target="_blank">BOJ 11053 가장 긴 증가하는 부분 수열</a>

<br>

### 💡 조건

1.  수열 A가 주어졌을 때 **가장 긴 증가하는 부분 수열**을 구하는 문제.

2.  예를 들어 A = {10, 20, 10, 30, 20, 50} 인 경우  
    가장 긴 증가하는 부분 수열은 {10, 20, 30, 50} 이고 길이는 4이다.

3.  **연속일 필요는 없고** 순서만 유지되면 된다.

4.  수열의 크기 N은 1 이상 1,000 이하, 각 원소는 1 이상 1,000 이하이다.

5.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
6
10 20 10 30 20 50
```

#### 실행결과

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  `dp[i]` 를 **i번째 원소로 끝나는 증가 부분 수열의 최대 길이**로 둔다.  
    끝나는 위치를 고정하면 앞쪽은 이미 구해둔 값을 쓸 수 있다.

2.  자기 혼자만으로도 길이 1이므로 **모든 칸을 1로 시작**한다.

3.  i 앞의 모든 원소 j를 보면서, **`arr[j]` 가 `arr[i]` 보다 작으면** 그 뒤에 자기를 붙일 수 있다.

    ```py
    if arr[i] > arr[j]:
        dp[i] = max(dp[i], dp[j] + 1)
    ```

4.  "증가"이므로 **같은 값은 붙일 수 없다.** 등호를 넣으면 안 된다.

5.  답은 `dp[n-1]` 이 아니라 **`dp` 전체의 최댓값**이다.  
    가장 긴 수열이 마지막 원소에서 끝난다는 보장이 없기 때문이다.

6.  N이 1,000 이라 N<sup>2</sup> 으로 충분하다.  
    N이 더 컸다면 이분 탐색을 섞은 방법을 써야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().strip())
arr = list(map(int, stdin.readline().split()))

dp = [0 for _ in range(n)]

for i in range(n):
    dp[i] = 1
    for j in range(i):
        if arr[i] > arr[j]:
            dp[i] = max(dp[i], dp[j] + 1)


print(max(dp))
```

<br>

### 💾 느낀점

1.  **끝나는 위치를 고정하는** DP 의 가장 기본적인 형태였다.  
    [2643번 색종이 올려 놓기](/posts/problem-solving/boj-2643-%EC%83%89%EC%A2%85%EC%9D%B4-%EC%98%AC%EB%A0%A4-%EB%86%93%EA%B8%B0-with-python/)도 정렬을 한 번 거치면 결국 이 문제가 된다.

2.  답을 `dp[n-1]` 로 출력하면 틀린다.  
    예제에서도 마지막 원소가 가장 긴 수열의 끝이라 헷갈리기 쉬운데, 그렇지 않은 입력이 많다.

3.  N이 더 커지면 N<sup>2</sup> 으로는 안 되고 이분 탐색이 필요하다는 것도 같이 알아두면 좋겠다.
