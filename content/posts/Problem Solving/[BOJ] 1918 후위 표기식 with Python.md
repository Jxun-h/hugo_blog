---
author: ["Jxun-h"]
title: "[BOJ] 1918 후위 표기식 with Python"
date: "2026-12-15 21:38:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1918" target="_blank">BOJ 1918 후위 표기식</a>

<br>

### 💡 조건

1.  **중위 표기식**을 **후위 표기식**으로 바꾼다.

2.  피연산자는 알파벳 대문자이고, 연산자는 +, -, *, /, 괄호다.

3.  **스택, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
A*(B+C)
```

#### 실행결과 1

```py
ABC+*
```

#### 예제 2

```py
A+B
```

#### 실행결과 2

```py
AB+
```

#### 예제 3

```py
A+B*C
```

#### 실행결과 3

```py
ABC*+
```

#### 예제 4

```py
A+B*C-D/E
```

#### 실행결과 4

```py
ABC*+DE/-
```

<br>

### ⌨️ 문제 풀이

1.  피연산자는 **나오는 대로 바로** 결과에 붙인다.

2.  연산자는 **스택에 쌓되**, 자기보다 **우선순위가 같거나 높은 연산자**를 먼저 꺼내 붙인다.

    ```py
    elif i == '*' or i == '/':
        while stack and (stack[-1] == '*' or stack[-1] == '/'):
            res += stack.pop()
        stack.append(i)
    ```

3.  `+`, `-` 는 우선순위가 낮으므로 **여는 괄호를 만날 때까지** 모두 꺼낸다.

4.  여는 괄호는 그대로 쌓고, 닫는 괄호를 만나면 **여는 괄호가 나올 때까지** 꺼낸 뒤 괄호를 버린다.

5.  마지막에 스택에 남은 연산자를 모두 붙인다.

6.  괄호가 우선순위의 벽 역할을 해서, 꺼내는 범위를 제한하는 것이 이 알고리즘의 핵심이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = list(stdin.readline().rstrip())
stack = []
res = ''

for i in s:
    if i.isalpha():
        res += i
    else:
        if i == '(':
            stack.append(i)

        elif i == '*' or i == '/':
            while stack and (stack[-1] == '*' or stack[-1] == '/'):
                res += stack.pop()
            stack.append(i)

        elif i == '+' or i == '-':
            while stack and stack[-1] != '(':
                res += stack.pop()
            stack.append(i)

        elif i == ')':
            while stack and stack[-1] != '(':
                res += stack.pop()
            stack.pop()

while stack:
    res += stack.pop()

print(res)
```

<br>

### 💾 느낀점

우선순위에 따라 언제 꺼내고 언제 쌓는지를 정리하는 것이 전부였고, 그 규칙이 곧 코드가 됐다.
괄호를 "그 안쪽만 비우는 벽"으로 보면 네 갈래 조건이 자연스럽게 정리된다.
