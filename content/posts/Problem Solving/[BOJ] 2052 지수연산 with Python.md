---
author: ["Jxun-h"]
title: "[BOJ] 2052 지수연산 with Python"
date: "2026-12-15 20:15:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2052" target="_blank">BOJ 2052 지수연산</a>

<br>

### 💡 조건

1.  양의 정수 N이 주어진다.

2.  **1 / 2^N** 의 정확한 값을 소수로 출력한다.

3.  뒤에 불필요한 0을 붙이면 안 된다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
0.03125
```

<br>

### ⌨️ 문제 풀이

1.  `1 / 2^N` 은 소수점 아래 **정확히 N자리**에서 끝난다.
    2의 거듭제곱으로 나눈 값은 유한소수이기 때문이다.

2.  그래서 소수점 아래 N자리로 출력하면 **불필요한 0 없이** 딱 맞는다.

    ```py
    print("%.{}f".format(n) % pow(2, -1 * n))
    ```

3.  형식 문자열의 자릿수를 N으로 만들어 끼워 넣었다.

4.  `pow(2, -n)` 은 실수라, N이 아주 커지면 정확한 값을 담지 못한다.
    그럴 때는 `Decimal` 을 쓰거나 **5를 N번 곱해** 자릿수를 직접 만들면 된다.
    `1/2^N = 5^N / 10^N` 이기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
print("%.{}f".format(n) % pow(2, -1 * n))
```

<br>

### 💾 느낀점

유한소수의 자릿수가 N과 정확히 같다는 점을 알면 출력 형식이 저절로 정해진다.
실수로 계산한 부분은 입력이 커지면 위험한 자리라, 5의 거듭제곱으로 만드는 방법도 함께 적어 두었다.
