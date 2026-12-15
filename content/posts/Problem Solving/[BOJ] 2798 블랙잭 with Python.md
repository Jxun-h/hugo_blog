---
author: ["Jxun-h"]
title: "[BOJ] 2798 블랙잭 with Python"
date: "2026-12-15 21:56:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2798" target="_blank">BOJ 2798 블랙잭</a>

<br>

### 💡 조건

1.  카드 N장 중 **세 장**을 골라 합이 **M을 넘지 않으면서 가장 큰** 값을 만든다.

2.  그 합을 출력한다.

3.  **브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 21
5 6 7 8 9
```

#### 실행결과 1

```py
21
```

#### 예제 2

```py
10 500
93 181 245 214 315 36 185 138 216 295
```

#### 실행결과 2

```py
497
```

<br>

### ⌨️ 문제 풀이

1.  N이 작아 **세 장을 고르는 모든 경우**를 확인해도 된다.

2.  제출한 코드는 방문 표시를 두고 재귀로 세 장을 고른다.

    ```py
    if visited[i] == 0:
        visited[i] = 1
        solve(cnt + 1, res + arr[i])
        visited[i] = 0
    ```

3.  세 장이 모이면 합이 M 이하인지 보고 최댓값을 갱신한다.

4.  이 방식은 **순서가 다른 같은 조합을 여러 번** 세므로 중복이 많다.
    삼중 반복으로 `i < j < k` 를 쓰거나 `itertools.combinations` 를 쓰면 중복이 사라진다.

5.  M을 넘지 않는 경우만 후보로 삼는 것이 조건의 전부다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit

setrecursionlimit(10 ** 7)

n, m = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))
visited = [0 for _ in range(n)]
ans = 0


def solve(cnt, res):
    if cnt == 3:
        if res <= m:
            global ans
            ans = max(ans, res)
        return

    for i in range(n):
        if visited[i] == 0:
            visited[i] = 1
            solve(cnt + 1, res + arr[i])
            visited[i] = 0


solve(0, 0)
print(ans)
```

<br>

### 💾 느낀점

완전 탐색으로 푸는 기본 문제인데, 조합이 아니라 순열처럼 돌아 중복이 생기는 구조였다.
세 장을 고르는 문제에서는 인덱스 순서를 고정해 두는 편이 훨씬 깔끔하다.
