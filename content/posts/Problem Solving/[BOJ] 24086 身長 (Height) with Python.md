---
author: ["Jxun-h"]
title: "[BOJ] 24086 身長 (Height) with Python"
date: "2026-12-18 10:28:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24086" target="_blank">BOJ 24086 身長 (Height)</a>

<br>

### 💡 조건

1.  1년 전 키 **A**와 현재 키 **B**가 두 줄에 걸쳐 주어진다. (100 ≤ A < B ≤ 200)

2.  1년 동안 자란 키(**B - A**)를 단위 없이 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
150
155
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
100
101
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
100
200
```

#### 실행결과 3

```py
100
```

<br>

### ⌨️ 문제 풀이

1.  두 줄의 정수를 각각 `a, b` 로 입력받는다.

2.  현재 키에서 1년 전 키를 뺀 `b - a` 를 출력한다.

    ```py
    a, b = int(input()), int(input())
    print(b - a)
    ```

<br>

### 🖥 소스 코드

```py
a, b = int(input()), int(input())
print(b - a)
```

<br>

### 💾 느낀점

두 정수의 차를 구하는 가장 단순한 사칙연산 문제였다.
A < B가 보장돼 있어 절댓값 처리도 필요 없었다.
