---
author: ["Jxun-h"]
title: "[BOJ] 14918 더하기 with Python"
date: "2026-12-10 09:18:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14918" target="_blank">BOJ 14918 더하기</a>

<br>

### 💡 조건

1.  두 개의 정수 a와 b가 주어진다.

2.  **a+b** 를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
4 5
```

#### 실행결과 2

```py
9
```

<br>

### ⌨️ 문제 풀이

1.  한 줄을 잘라 정수로 바꾼 뒤 더하면 된다.

    ```py
    print(sum(list(map(int, stdin.readline().split()))))
    ```

2.  두 값을 따로 받아 `a + b` 로 적어도 같지만, `sum` 을 쓰면 개수에 상관없이 동작한다.

3.  이 문제는 여러 언어의 입출력 방법을 보여 주는 예제가 함께 실려 있어, 언어마다 입력 받는 법을 비교해 보기 좋다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(sum(list(map(int, stdin.readline().split()))))
```

<br>

### 💾 느낀점

A+B 와 같은 문제지만, 지문에 언어별 입출력 예제가 붙어 있다는 점이 달랐다.
파이썬에서는 한 줄을 잘라 더하는 것이 가장 짧은 형태라고 생각한다.
