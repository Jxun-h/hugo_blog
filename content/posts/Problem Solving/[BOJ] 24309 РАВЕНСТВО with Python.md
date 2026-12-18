---
author: ["Jxun-h"]
title: "[BOJ] 24309 РАВЕНСТВО with Python"
date: "2026-12-18 10:38:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "임의 정밀도 / 큰 수 연산", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24309" target="_blank">BOJ 24309 РАВЕНСТВО</a>

<br>

### 💡 조건

1.  세 자연수 **a, b, c**가 줄을 바꾸어 주어진다. (0 < c < b ≤ 10¹⁰⁰, 0 < a ≤ 10¹⁷)

2.  등식 **a · x = b - c** 를 만족하는 자연수 **x**를 출력한다.

3.  **임의 정밀도 / 큰 수 연산, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
20
8
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  등식 `a · x = b - c` 를 `x` 에 대해 정리하면 `x = (b - c) / a` 이며, 해가 항상 정수임이 보장된다.

2.  `b, c` 가 최대 `10¹⁰⁰` 에 달하는 큰 수이지만 파이썬 정수 연산으로 그대로 계산할 수 있다.

    ```py
    a = int(input())
    b = int(input())
    c = int(input())

    print((b-c) // a)
    ```

3.  실수 오차가 생기지 않도록 정수 나눗셈 `//` 을 사용한다.

<br>

### 🖥 소스 코드

```py
a = int(input())
b = int(input())
c = int(input())

print((b-c) // a)
```

<br>

### 💾 느낀점

불가리아어 지문이지만 핵심 식 `a·x = b-c` 가 그대로 나와 있어 조건을 파악하기 쉬웠다.
수가 10¹⁰⁰까지 커서 일반 나눗셈 `/` 대신 정수 나눗셈 `//` 을 쓰는 점만 챙겼다.
