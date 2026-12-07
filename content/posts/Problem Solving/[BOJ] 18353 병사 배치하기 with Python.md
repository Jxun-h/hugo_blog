---
author: ["Jxun-h"]
title: "[BOJ] 18353 병사 배치하기 with Python"
date: "2026-12-07 02:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18353" target="_blank">BOJ 18353 병사 배치하기</a>

<br>

### 💡 조건

1.  N명의 병사가 무작위로 나열되어 있고 각 병사는 **전투력**을 가지고 있다.

2.  병사를 배치할 때는 **전투력이 높은 병사가 앞쪽에 오도록 내림차순**으로 배치하고자 한다.

3.  **특정 위치의 병사를 열외시키는 방법**만 쓸 수 있고,  
    남아있는 병사의 수가 최대가 되도록 하고 싶다.

4.  **열외시켜야 하는 병사의 수**를 출력하는 문제.

5.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
7
15 11 4 8 5 2 4
```

#### 실행결과

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  열외시키는 수를 최소로 하려면 **남기는 병사를 최대로** 하면 된다.  
    남는 병사들은 순서를 바꾸지 않고 **내림차순**이어야 하므로,  
    **가장 긴 감소 부분 수열**을 찾는 문제가 된다.

2.  감소 부분 수열은 **배열을 뒤집으면 증가 부분 수열**이 된다.  
    그래서 입력을 뒤집고 [11053번 LIS](/posts/problem-solving/boj-11053-%EA%B0%80%EC%9E%A5-%EA%B8%B4-%EC%A6%9D%EA%B0%80%ED%95%98%EB%8A%94-%EB%B6%80%EB%B6%84-%EC%88%98%EC%97%B4-with-python/)를 그대로 돌렸다.

    ```py
    arr.reverse()
    ```

3.  `dp[i]` 를 **i번째로 끝나는 증가 부분 수열의 최대 길이**로 두고 모두 1로 시작한다.

    ```py
    if arr[i] > arr[j]:
        dp[i] = max(1 + dp[j], dp[i])
    ```

4.  답은 **전체 인원에서 남길 수 있는 최대 인원을 뺀 값**이다.

    ```py
    return n - max(dp)
    ```

5.  예제에서 `15 11 8 5 4` 다섯 명을 남길 수 있으므로 7 - 5 = 2 가 된다.

6.  뒤집지 않고 부등호만 바꿔도 되지만, **이미 풀어본 문제로 바꾸는 쪽**이 실수가 적었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solution(n ,arr):
    arr.reverse()

    dp = [1] * (n + 1)

    for i in range(n):
        for j in range(0, i):
            if arr[i] > arr[j]:
                dp[i] = max(1 + dp[j], dp[i])

    return n - max(dp)


print(solution(int(stdin.readline()), list(map(int, stdin.readline().split()))))
```

<br>

### 💾 느낀점

1.  **"최소로 빼기"를 "최대로 남기기"로 뒤집은 것**이 풀이의 시작이었다.  
    빼는 쪽을 직접 세려고 하면 훨씬 복잡해진다.

2.  감소 수열을 **배열을 뒤집어 증가 수열로 바꾸는 방법**이 깔끔했다.  
    부등호를 바꾸는 것과 같은 일이지만, 아는 문제로 환원하는 쪽이 안전하다.

3.  문제 설명이 길어서 복잡해 보였는데, 정리하면 LIS 한 줄이었다.  
    **긴 지문에서 핵심 문장만 뽑는 연습**이 필요하다는 생각이 들었다.
