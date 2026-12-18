---
author: ["Jxun-h"]
title: "[BOJ] 14426 접두사 찾기 with Python"
date: "2026-12-18 11:54:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "이분 탐색", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14426" target="_blank">BOJ 14426 접두사 찾기</a>

<br>

### 💡 조건

1.  집합 **S**를 이루는 **N개** (1 ≤ N ≤ 10,000)의 문자열과 검사할 **M개** (1 ≤ M ≤ 10,000)의 문자열이 주어진다.

2.  검사할 M개의 문자열 중, **집합 S의 문자열 적어도 하나의 접두사**인 문자열의 개수를 출력한다.

3.  **문자열, 이분 탐색, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 10
baekjoononlinejudge
startlink
codeplus
sundaycoding
codingsh
baekjoon
star
start
code
sunday
coding
cod
online
judge
plus
```

#### 실행결과 1

```py
7
```

<br>

### ⌨️ 문제 풀이

1.  집합 S의 문자열 리스트 `strings` 를 사전 순으로 정렬(`strings.sort()`)한다.

2.  사전 순 정렬 상태에서는 어떤 문자열 `ts` 를 접두사로 가지는 원소가 존재한다면, `ts` 이상인 첫 위치 `idx = bisect_left(strings, ts)` 에 반드시 그 원소가 놓이게 된다.

    ```py
    for _ in range(m):
        ts = stdin.readline().rstrip()
        idx = bisect_left(strings, ts)

        if idx < n and strings[idx].startswith(ts):
            answer += 1
    ```

3.  따라서 `idx < n` 이고 `strings[idx].startswith(ts)` 가 참일 때마다 `answer += 1` 을 누적해 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from bisect import bisect_left

n, m = map(int, stdin.readline().split())
strings = [stdin.readline().rstrip() for _ in range(n)]
strings.sort()

answer = 0
for _ in range(m):
    ts = stdin.readline().rstrip()
    idx = bisect_left(strings, ts)
    
    if idx < n and strings[idx].startswith(ts):
        answer += 1

print(answer)
```

<br>

### 💾 느낀점

트라이를 직접 만들지 않고도 집합 S를 사전 순으로 정렬한 뒤 `bisect_left` 로 가장 가까운 위치 하나만 `startswith` 로 확인하면 된다는 점이 깔끔했다.
구현이 짧고 파이썬 표준 라이브러리만으로 빠르게 동작했다.
