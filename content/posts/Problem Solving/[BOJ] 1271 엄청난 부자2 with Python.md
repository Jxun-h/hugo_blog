---
author: ["Jxun-h"]
title: "[BOJ] 1271 엄청난 부자2 with Python"
date: "2026-12-15 19:16:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1271" target="_blank">BOJ 1271 엄청난 부자2</a>

<br>

### 💡 조건

1.  돈 **n원**을 생명체 **m명**에게 똑같이 나눠 준다.

2.  한 명이 받는 금액과 **남는 금액**을 두 줄로 출력한다.

3.  수가 매우 크다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1000 100
```

#### 실행결과 1

```py
10
0
```

<br>

### ⌨️ 문제 풀이

1.  몫과 나머지를 구하는 것이 전부다.

    ```py
    print(n // m)
    print(n % m)
    ```

2.  이 문제의 핵심은 **수가 매우 크다**는 점이다.
    자릿수가 많아 일반적인 정수형에 담기지 않는다.

3.  파이썬은 정수의 자릿수 제한이 없어 **그대로 읽어 나누면** 된다.
    다른 언어라면 큰 수 연산을 직접 구현하거나 전용 자료형을 써야 한다.

4.  `divmod(n, m)` 으로 한 번에 구할 수도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline

n, m = ipt().rstrip().split()
n, m = int(n), int(m)

print(n // m)
print(n % m)
```

<br>

### 💾 느낀점

다른 언어에서는 큰 수 연산 문제인데 파이썬에서는 나눗셈 두 줄로 끝난다.
언어가 문제의 난이도를 바꾸는 가장 분명한 예라서 기억에 남는다.
