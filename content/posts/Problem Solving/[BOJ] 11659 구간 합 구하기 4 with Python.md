---
author: ["Jxun-h"]
title: "[BOJ] 11659 구간 합 구하기 4 with Python"
date: "2026-12-15 22:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11659" target="_blank">BOJ 11659 구간 합 구하기 4</a>

<br>

### 💡 조건

1.  수 N개가 주어지고, **구간 [i, j]의 합**을 묻는 질의가 M개 들어온다.

2.  각 질의의 답을 한 줄씩 출력한다.

3.  **누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
5 4 3 2 1
1 3
2 4
5 5
```

#### 실행결과 1

```py
12
9
1
```

<br>

### ⌨️ 문제 풀이

1.  질의마다 더하면 느리므로 **누적 합**을 먼저 만든다.

    ```py
    for i in range(1, n):
        arr[i] += arr[i - 1]
    ```

2.  구간 합은 누적 합의 차이다. 시작이 1이면 뺄 것이 없다.

    ```py
    print(arr[b - 1] - (arr[a - 2] if a - 2 > -1 else 0))
    ```

3.  배열 앞에 0을 하나 두면 그 조건도 사라진다.

4.  11441(합 구하기)과 같은 문제다. 값이 바뀌지 않으므로 누적 합으로 충분하다.

5.  질의가 많아 `sys.stdin` 으로 읽는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))
for i in range(1, n):
    arr[i] += arr[i - 1]

for _ in range(m):
    a, b = map(int, stdin.readline().split())
    print(arr[b - 1] - (arr[a - 2] if a - 2 > -1 else 0))
```

<br>

### 💾 느낀점

누적 합의 가장 기본 형태라, 경계 처리를 어떻게 다루는지만 보면 되는 문제였다.
앞에 0을 하나 두는 관행을 쓰면 조건문이 사라진다는 점을 코드 비교로 확인할 수 있었다.
