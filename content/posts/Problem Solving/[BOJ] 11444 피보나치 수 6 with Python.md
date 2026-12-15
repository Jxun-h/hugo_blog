---
author: ["Jxun-h"]
title: "[BOJ] 11444 피보나치 수 6 with Python"
date: "2026-12-15 19:11:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11444" target="_blank">BOJ 11444 피보나치 수 6</a>

<br>

### 💡 조건

1.  n번째 **피보나치 수**를 1,000,000,007로 나눈 나머지를 출력한다.

2.  n이 매우 커서 하나씩 더해 갈 수 없다.

3.  **수학, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1000
```

#### 실행결과 1

```py
517691607
```

<br>

### ⌨️ 문제 풀이

1.  피보나치 수는 **행렬의 거듭제곱**으로 구할 수 있다.
    `[[1,1],[1,0]]` 를 n제곱하면 그 안에 F(n)이 들어 있다.

2.  n이 크므로 **제곱을 반복해** 지수를 반으로 줄이는 방식(분할 정복)을 쓴다.
    n을 이진수로 바꿔 1인 자리마다 해당 제곱을 곱했다.

    ```py
    n = bin(int(stdin.readline()))[2:]
    for i in range(len(n)):
        if n[-1-i] == '1':
            result = matrix_mul(result, matrix_mul_self(i))
    ```

3.  `matrix_mul_self(i)` 는 기본 행렬을 i번 제곱해 **2^i 제곱**을 만든다.

4.  곱할 때마다 1,000,000,007로 나눠 값이 커지지 않게 했다.

5.  결과 행렬의 `[0][1]` 자리가 F(n)이다.

6.  거듭제곱을 매번 처음부터 다시 만들기 때문에 같은 계산이 반복된다.
    한 번 만든 제곱을 재사용하면 반복 횟수를 더 줄일 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def matrix_mul_self(n):
    base = [[1, 1], [1, 0]]
    result = [[1, 1], [1, 0]]

    for _ in range(n):
        result = [[0, 0], [0, 0]]
        for i in range(2):
            for j in range(2):
                for k in range(2):
                    result[i][j] += (base[i][k] * base[k][j]) % 1000000007
        base = result
    return base


def matrix_mul(a, b):
    result = [[0, 0], [0, 0]]
    for i in range(2):
        for j in range(2):
            for k in range(2):
                result[i][j] += (a[i][k] * b[k][j]) % 1000000007
    return result


n = bin(int(stdin.readline()))[2:]

result = [[1, 0], [0, 1]]
for i in range(len(n)):
    if n[-1-i] == '1':
        result = matrix_mul(result, matrix_mul_self(i))

print(result[0][1] % 1000000007)
```

<br>

### 💾 느낀점

피보나치를 행렬로 바꾸는 발상은 외워 두지 않으면 떠올리기 어려운 쪽이었다.
지수를 이진수로 보고 1인 자리만 곱한다는 거듭제곱의 기본 틀이 여기서도 그대로 쓰인다는 점이 인상적이었다.
