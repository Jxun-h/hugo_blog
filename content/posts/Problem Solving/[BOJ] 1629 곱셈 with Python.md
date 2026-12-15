---
author: ["Jxun-h"]
title: "[BOJ] 1629 곱셈 with Python"
date: "2026-12-15 19:47:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1629" target="_blank">BOJ 1629 곱셈</a>

<br>

### 💡 조건

1.  자연수 **A를 B번 곱한 수**를 **C로 나눈 나머지**를 구한다.

2.  A, B, C는 모두 2,147,483,647 이하다.

3.  **수학, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 11 12
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  B번 곱하면 시간이 모자란다. **지수를 절반씩 줄이는** 분할 정복을 쓴다.

2.  A^B는 B가 짝수면 `(A^(B/2))²`, 홀수면 `(A^(B/2))² × A` 다.

    ```py
    temp = solve(a, b // 2, c)
    if b % 2 == 0:
        return temp * temp % c
    else:
        return temp * temp * a % c
    ```

3.  절반을 **한 번만 계산해 재사용**하는 것이 핵심이다.
    두 번 호출하면 반으로 줄인 의미가 없어진다.

4.  곱할 때마다 C로 나눈 나머지를 취한다. 나머지 연산은 곱셈과 순서를 바꿔도 결과가 같다.

5.  지수가 2^31이어도 절반씩 줄이면 30여 번이면 끝난다.

6.  C가 1이면 나머지가 항상 0인데, 마지막에 한 번 더 나머지를 취하므로 그대로 처리된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c = map(int, stdin.readline().split())


def solve(a, b, c):
    if b == 1:
        return a
    temp = solve(a, b // 2, c)
    if b % 2 == 0:
        return temp * temp % c
    else:
        return temp * temp * a % c


print(solve(a, b, c) % c)
```

<br>

### 💾 느낀점

거듭제곱을 절반씩 줄이는 방법은 다른 문제에서도 반복해서 쓰이는 기본 도구다.
절반 결과를 변수에 담아 두는 것과 재귀를 두 번 부르는 것의 차이가 이 문제의 전부라고 해도 된다.
