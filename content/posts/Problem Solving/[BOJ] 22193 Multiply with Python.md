---
author: ["Jxun-h"]
title: "[BOJ] 22193 Multiply with Python"
date: "2026-12-18 09:58:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "임의 정밀도 / 큰 수 연산", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/22193" target="_blank">BOJ 22193 Multiply</a>

<br>

### 💡 조건

1.  두 음이 아닌 정수 **A, B**의 자릿수 **N, M** (1 ≤ N, M ≤ 50,000)이 첫 줄에 주어진다.

2.  둘째 줄과 셋째 줄에 각각 **A**와 **B**가 주어질 때, **A × B**의 결과를 출력한다.

3.  **임의 정밀도 / 큰 수 연산, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
123
4567
```

#### 실행결과 1

```py
561741
```

#### 예제 2

```py
3 1
100
0
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  첫 줄의 자릿수 `n, m` 을 먼저 읽는다.

2.  파이썬의 `int` 는 자릿수 제한이 없는 큰 정수를 기본 지원하므로, 두 줄을 `int` 로 변환해 바로 곱해서 출력한다.

    ```py
    n, m = map(int, stdin.readline().split())
    print(int(stdin.readline()) * int(stdin.readline()))
    ```

3.  자릿수가 최대 50,000자리라 C/C++에서는 FFT나 큰 수 곱셈을 구현해야 하지만 파이썬에서는 기본 곱셈 연산으로 처리된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
print(int(stdin.readline()) * int(stdin.readline()))
```

<br>

### 💾 느낀점

최대 5만 자리 곱셈이라 본래는 큰 수 곱셈 알고리즘이 필요한 문제인데, 파이썬의 임의 정밀도 정수 덕분에 두 줄로 끝났다.
언어 특성이 문제 난이도를 얼마나 크게 바꾸는지 실감했던 문제다.
