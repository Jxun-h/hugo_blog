---
author: ["Jxun-h"]
title: "[BOJ] 1248 Guess with Python"
date: "2026-12-08 09:01:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1248" target="_blank">BOJ 1248 Guess</a>

<br>

### 💡 조건

1.  정수 수열 a₁, a₂, …, aₙ 에 대해 **부호 행렬 S** 를 다음과 같이 정의한다.

2.  1 ≤ i ≤ j ≤ n 에 대해 **aᵢ + … + aⱼ > 0 이면 `+`**, **< 0 이면 `-`**, 그 외에는 **`0`** 이다.

3.  부호 행렬이 주어졌을 때 **그 행렬을 만드는 수열 하나**를 찾는다.

4.  첫 줄에 n이 주어지고, 둘째 줄에 행렬의 **위쪽 삼각 부분을 행 순서로 이어 붙인 문자열**이 주어진다.

5.  수열이 여러 개면 **아무거나 출력**해도 되며, 모든 정수는 **-10 이상 10 이하**여야 한다.

6.  **백트래킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
-+0++++--+
```

#### 실행결과 1

```py
-1 3 -2 1
```

#### 예제 2

```py
2
+++
```

#### 실행결과 2

```py
1 1
```

#### 예제 3

```py
5
++0+-+-+--+-+--
```

#### 실행결과 3

```py
1 1 -2 3 -4
```

<br>

### ⌨️ 문제 풀이

1.  수열을 **앞에서부터 한 칸씩 정해 나가면서**, 정할 때마다 지금까지의 부분합 부호가 맞는지 확인한다.  
    틀리면 더 내려가지 않고 바로 되돌아온다.

2.  먼저 입력 문자열을 **2차원 행렬 `S`** 로 복원한다. `+` 는 1, `-` 는 -1, `0` 은 0이다.

    ```py
    for i in range(N):
        for j in range(i, N):
            temp = arr.pop(0)
    ```

3.  `ck(idx)` 는 **`idx` 번째 값을 끝으로 하는 모든 구간합**의 부호를 검사한다.  
    `i` 를 `idx` 에서 0까지 내리면서 누적하면 `S[i][idx]` 와 비교할 수 있다.

    ```py
    for i in range(idx, -1, -1):
        hap += result[i]
        if hap == 0 and S[i][idx] != 0:
            return False
    ```

4.  새 값을 정할 때 **새로 생기는 구간은 끝이 `idx` 인 것들뿐**이다. 그래서 이것만 보면 충분하다.

5.  `solve(idx)` 는 `idx` 번째 값을 정한다. `S[idx][idx]` 가 0이면 그 값은 반드시 0이므로 바로 다음으로 넘어간다.

    ```py
    if S[idx][idx] == 0:
        result[idx] = 0
        return solve(idx + 1)
    ```

6.  0이 아니면 **부호에 맞는 1부터 10까지의 값**을 넣어 본다.  
    `S[idx][idx]` 가 1이면 1~10, -1이면 -1~-10 이 되도록 곱한다.

    ```py
    result[idx] = S[idx][idx] * i
    ```

7.  `ck(idx)` 를 통과하고 그 뒤까지 성공하면 `True` 를 돌려 전체를 끝낸다.

8.  통과하지 못하면 다음 값을 시도하고, 전부 실패하면 `False` 를 돌려 위에서 다른 값을 고르게 한다.

9.  부호 검사를 **넣는 즉시** 하기 때문에 가지치기가 강하게 걸려 n이 10이어도 금방 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def ck(idx):
    hap = 0
    for i in range(idx, -1, -1):
        hap += result[i]
        if hap == 0 and S[i][idx] != 0:
            return False
        elif hap < 0 and S[i][idx] >= 0:
            return False
        elif hap > 0 and S[i][idx] <= 0:
            return False
    return True


def solve(idx):
    if idx == N:
        return True

    if S[idx][idx] == 0:
        result[idx] = 0
        return solve(idx + 1)

    for i in range(1, 11):
        result[idx] = S[idx][idx] * i

        if ck(idx) and solve(idx + 1):
            return True

    return False


N = int(stdin.readline())
arr = list(stdin.readline().rstrip())

S = [[0] * N for i in range(N)]
for i in range(N):
    for j in range(i, N):
        temp = arr.pop(0)
        if temp == '+':
            S[i][j] = 1
        elif temp == '-':
            S[i][j] = -1

result = [0] * N
solve(0)
print(*result)
```

<br>

### 💾 느낀점

1.  **값을 정할 때마다 바로 검사해서 틀리면 되돌리는** 백트래킹의 교과서 같은 문제였다.  
    끝까지 다 채우고 검사했으면 21¹⁰ 이라 절대 안 끝난다.

2.  새 값을 넣었을 때 **새로 생기는 구간이 끝이 그 자리인 것들뿐**이라는 관찰이 핵심이었다.  
    이걸 몰랐으면 매번 전체 행렬을 다시 검사했을 것이다.

3.  대각선 `S[i][i]` 가 그 값 자체의 부호라서, 0이면 고민할 것도 없이 0으로 박아 넣을 수 있었다.

4.  값의 범위가 -10~10 으로 묶여 있는 게 다행이었다.  
    범위가 없었으면 어디까지 시도해야 할지 정하기 어려웠을 것 같다.
