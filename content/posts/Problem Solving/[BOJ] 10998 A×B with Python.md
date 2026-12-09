---
author: ["Jxun-h"]
title: "[BOJ] 10998 A×B with Python"
date: "2026-12-09 17:00:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10998" target="_blank">BOJ 10998 A×B</a>

<br>

### 💡 조건

1.  첫째 줄에 A와 B가 주어진다. (0 < A, B < 10)

2.  **A×B** 를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
3 4
```

#### 실행결과 2

```py
12
```

<br>

### ⌨️ 문제 풀이

1.  한 줄을 읽어 두 정수로 나눈 뒤 곱해 출력하면 끝난다.

    ```py
    n, m = map(int, stdin.readline().split())
    print(n * m)
    ```

2.  `split()` 이 공백 기준으로 잘라 주고 `map(int, ...)` 이 두 값을 정수로 바꾼다.

3.  값의 범위가 한 자리 수라 자료형을 신경 쓸 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
print(n * m)
```

<br>

### 💾 느낀점

A+B 와 연산자만 다른 문제였다. 입력 한 줄을 두 값으로 나누는 형태에 익숙해지는 용도로 보면 될 것 같다.
