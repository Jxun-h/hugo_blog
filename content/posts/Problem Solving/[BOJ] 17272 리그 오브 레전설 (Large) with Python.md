---
author: ["Jxun-h"]
title: "[BOJ] 17272 리그 오브 레전설 (Large) with Python"
date: "2026-12-21 14:25:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다이나믹 프로그래밍", "수학", "분할 정복을 이용한 거듭제곱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17272" target="_blank">BOJ 17272 리그 오브 레전설 (Large)</a>

<br>

### 💡 조건

1.  싸움 시간 **N** (1 ≤ N ≤ 10¹⁸)과 B 스킬의 시전 시간 **M** (2 ≤ M ≤ 100)이 주어진다.

2.  시전 시간이 1초인 A 스킬과 **M초**인 B 스킬만 사용해 빈 시간 없이 정확히 **N초**를 채우는 스킬 조합의 수를 `1,000,000,007` 로 나눈 나머지를 출력한다.

3.  **다이나믹 프로그래밍, 분할 정복을 이용한 거듭제곱 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 2
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
3 2
```

#### 실행결과 2

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  `dp[n]` 을 `n` 초를 채우는 경우의 수라고 하면 마지막에 A 스킬(1초) 또는 B 스킬(`M` 초)을 쓰는 두 경우로 나뉘므로 점화식 `dp[n] = dp[n - 1] + dp[n - M]` (`n ≥ M`)이 성립한다.  
    `n < M` 이면 A 스킬만 쓸 수 있어 `1` 을 바로 반환한다.

2.  `N` 이 최대 `10¹⁸` 이므로 선형 DP 대신 크기 `M × M` 의 전이 행렬 `T` 를 세워 분할 정복 거듭제곱(`mat_pow`)으로 `O(M³ log N)` 에 계산한다.  
    첫 행에 `T[0][0] = 1`, `T[0][m - 1] = 1` 을 두고 부대각선 `T[i][i - 1] = 1` 로 이전 상태를 한 칸씩 밀어 주면, 초기 상태 `[1, 0, ..., 0]` 에 `Tⁿ` 을 곱한 첫 원소 `Tⁿ[0][0]` 이 곧 `dp[N]` 이 된다.

    ```py
    T = [[0] * m for _ in range(m)]
    T[0][0] = 1
    T[0][m - 1] = 1
    for i in range(1, m):
        T[i][i - 1] = 1

    ans_matrix = mat_pow(T, n, m)
    return ans_matrix[0][0]
    ```

3.  `M` 이 최대 100이라 파이썬에서 행렬 곱셈이 느려질 수 있으므로, `mat_mul` 에서 `i → k → j` 순서로 순회하면서 `a_ik == 0` 인 항은 건너뛰어 연산량을 줄였다.

<br>

### 🖥 소스 코드

```py
import sys

MOD = 1_000_000_007

def mat_mul(A, B, m):
    res = [[0] * m for _ in range(m)]
    for i in range(m):
        row_a = A[i]
        row_res = res[i]
        for k in range(m):
            a_ik = row_a[k]
            if a_ik == 0:
                continue
            row_b = B[k]
            for j in range(m):
                row_res[j] = (row_res[j] + a_ik * row_b[j]) % MOD
    return res

def mat_pow(matrix, exp, m):
    res = [[1 if i == j else 0 for j in range(m)] for i in range(m)]
    base = matrix
    while exp > 0:
        if exp & 1:
            res = mat_mul(res, base, m)
        base = mat_mul(base, base, m)
        exp >>= 1
    return res

def solve(n, m):
    if n < m:
        return 1

    T = [[0] * m for _ in range(m)]
    T[0][0] = 1
    T[0][m - 1] = 1
    for i in range(1, m):
        T[i][i - 1] = 1

    ans_matrix = mat_pow(T, n, m)
    return ans_matrix[0][0]

if __name__ == '__main__':
    input_data = sys.stdin.read().split()
    if input_data:
        N, M = int(input_data[0]), int(input_data[1])
        print(solve(N, M))
```

<br>

### 💾 느낀점

점화식 자체는 간단한 1차원 DP지만 `N ≤ 10¹⁸` 제약 때문에 `M × M` 행렬 거듭제곱으로 옮겨야 하는 문제였다.
전이 행렬의 `0` 원소 건너뛰기(`if a_ik == 0: continue`)와 행 참조 캐싱을 챙겨 파이썬으로도 시간 안에 안정적으로 통과했다.
