---
author: ["Jxun-h"]
title: "[BOJ] 23827 수열 (Easy) with Python"
date: "2026-12-18 10:28:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/23827" target="_blank">BOJ 23827 수열 (Easy)</a>

<br>

### 💡 조건

1.  길이 **N** (2 ≤ N ≤ 500,000)의 양의 정수 수열 **A₁, A₂, ..., Aₙ**이 주어진다.

2.  `1 ≤ i < j ≤ N` 인 모든 쌍 `(i, j)` 에 대해 **Aᵢ × Aⱼ** 의 합을 `1,000,000,007` 로 나눈 나머지를 출력한다.

3.  **수학, 누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 2 3
```

#### 실행결과 1

```py
11
```

<br>

### ⌨️ 문제 풀이

1.  N이 최대 500,000이므로 이중 반복문으로 모든 쌍을 구하면 시간 초과가 난다.

2.  수열 전체의 합 `s = sum(a)` 를 미리 구해 두면, 각 원소 `a[i]` 가 자기 자신을 제외한 나머지 원소들과 곱해지는 합은 `a[i] * (s - a[i])` 다.

    ```py
    s = sum(a)
    for i in range(n):
        r += a[i] * (s - a[i])
    ```

3.  이 식은 `(i, j)` 와 `(j, i)` 를 **두 번씩** 더하므로, 마지막에 `r // 2` 로 절반을 취한 뒤 `1000000007` 로 나눈 나머지를 출력한다.

    ```py
    print((r // 2) % 1000000007)
    ```

4.  파이썬의 큰 정수 덕분에 중간 합 `r` 을 2로 나눈 뒤에 모듈러를 적용해도 오버플로가 생기지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
a = list(map(int, stdin.readline().split()))
r = 0
s = sum(a)
for i in range(n):
    r += a[i] * (s - a[i])

print((r // 2) % 1000000007)
```

<br>

### 💾 느낀점

이중 합을 전체 합 `s` 로 묶어 O(N)으로 줄이는 대수 변형이 핵심이었다.
각 쌍이 두 번씩 더해지는 점만 마지막에 `// 2` 로 보정해 깔끔하게 마무리했다.
