---
author: ["Jxun-h"]
title: "[BOJ] 1935 후위 표기식2 with Python"
date: "2026-12-15 21:38:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1935" target="_blank">BOJ 1935 후위 표기식2</a>

<br>

### 💡 조건

1.  **후위 표기식**과 각 피연산자(A~Z)의 값이 주어진다.

2.  식을 계산한 결과를 **소수점 둘째 자리까지** 출력한다.

3.  **스택, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
ABC*+DE/-
1
2
3
4
5
```

#### 실행결과 1

```py
6.20
```

#### 예제 2

```py
1
AA+A+
1
```

#### 실행결과 2

```py
3.00
```

<br>

### ⌨️ 문제 풀이

1.  후위 표기식은 **스택 하나로** 계산된다.

2.  피연산자를 만나면 값을 스택에 넣는다.
    알파벳을 값으로 바꾸는 표는 미리 딕셔너리로 만들어 두었다.

    ```py
    alpha[chr(64 + i)] = int(stdin.readline())
    ```

3.  연산자를 만나면 **두 개를 꺼내 계산**하고 결과를 다시 넣는다.

4.  꺼내는 순서가 중요하다. **먼저 꺼낸 것이 뒤의 피연산자**이므로,
    뺄셈과 나눗셈에서 순서를 바꾸면 틀린다.

    ```py
    a = stack.pop()
    b = stack.pop()
    ...
    stack.append(b - a)
    ```

5.  마지막에 스택에 남은 하나가 결과다.

6.  1918(후위 표기식)에서 만든 식을 여기서 계산하는 셈이라, 두 문제가 짝을 이룬다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
h = list(stdin.readline().rstrip())
stack = []
alpha = {}

for i in range(1, n + 1):
    alpha[chr(64 + i)] = int(stdin.readline())

for i in h:
    if i.isalpha():
        stack.append(alpha[i])

    else:
        a = stack.pop()
        b = stack.pop()

        if i == '+':
            stack.append(b + a)

        elif i == '-':
            stack.append(b - a)

        elif i == '*':
            stack.append(b * a)

        else:
            stack.append(b / a)

print("%.2f" % stack[0])
```

<br>

### 💾 느낀점

후위 표기식이 왜 편한지 보여 주는 문제로, 괄호도 우선순위도 필요 없이 스택 하나면 끝난다.
뺄셈에서 꺼내는 순서를 뒤집으면 조용히 틀리기 때문에 그 부분만 조심하면 됐다.
