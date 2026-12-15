---
author: ["Jxun-h"]
title: "[BOJ] 15726 이칙연산 with Python"
date: "2026-12-15 19:36:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15726" target="_blank">BOJ 15726 이칙연산</a>

<br>

### 💡 조건

1.  세 수 A, B, C가 **순서 그대로** 주어진다.

2.  곱셈 기호 하나와 나눗셈 기호 하나를 넣어 만든 식 중 **가장 큰 값**을 출력한다.

3.  소수점 아래는 버린다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
32 16 8
```

#### 실행결과 1

```py
64
```

<br>

### ⌨️ 문제 풀이

1.  순서를 바꿀 수 없으므로 가능한 식은 **두 가지**뿐이다.
    `A × B ÷ C` 와 `A ÷ B × C` 다.

2.  둘을 계산해 큰 쪽을 고르고, 소수점을 버린다.

    ```py
    print(int(max([arr[0] * arr[1] / arr[2], arr[0] / arr[1] * arr[2]])))
    ```

3.  나눗셈을 실수로 해 두고 마지막에 `int` 로 버림한다.
    중간에 정수 나눗셈을 쓰면 값이 달라질 수 있다.

4.  문제에서 **1e-9 이하의 오차로 결과가 갈리는 입력은 없다**고 보장해 준다.
    그래서 실수 계산을 써도 안전하다.

5.  `A × C ÷ B` 는 순서를 바꾸는 것이라 허용되지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
arr = list(map(int, stdin.readline().split()))

print(int(max([arr[0] * arr[1] / arr[2], arr[0] / arr[1] * arr[2]])))
```

<br>

### 💾 느낀점

식의 가짓수가 두 개뿐이라는 것만 확인하면 비교 한 번으로 끝나는 문제였다.
실수 오차를 문제가 직접 보장해 준 덕분에 정수 연산으로 바꾸는 고민을 하지 않아도 됐다.
