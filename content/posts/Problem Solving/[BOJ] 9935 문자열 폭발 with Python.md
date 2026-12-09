---
author: ["Jxun-h"]
title: "[BOJ] 9935 문자열 폭발 with Python"
date: "2026-12-09 10:26:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9935" target="_blank">BOJ 9935 문자열 폭발</a>

<br>

### 💡 조건

1.  문자열에서 **폭발 문자열**을 모두 찾아 지우고 남은 부분을 이어 붙인다.

2.  이어 붙인 결과에 또 폭발 문자열이 생길 수 있으므로, **없어질 때까지 반복**한다.

3.  남은 문자가 없으면 `FRULA` 를 출력한다.

4.  문자열의 길이는 최대 **1,000,000**, 폭발 문자열은 36 이하다.

5.  **문자열, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
mirkovC4nizCC44
C4
```

#### 실행결과 1

```py
mirkovniz
```

#### 예제 2

```py
12ab112ab2ab
12ab
```

#### 실행결과 2

```py
FRULA
```

<br>

### ⌨️ 문제 풀이

1.  문자열에서 찾아 지우기를 반복하면 길이가 100만일 때 너무 느리다.
    대신 **스택에 한 글자씩 쌓으면서** 쌓는 순간에 폭발을 확인한다.

2.  글자를 넣은 뒤, 맨 위가 폭발 문자열의 **마지막 글자와 같을 때만** 확인한다.
    이 조건이 없으면 매번 뒤쪽을 잘라 비교하게 된다.

    ```py
    if stack[-1] == bomb[-1]:
        if stack[-b_len:] == list(bomb):
    ```

3.  맞으면 그 길이만큼 꺼내 버린다.
    꺼내고 나면 앞뒤가 자연스럽게 이어져, **새로 생기는 폭발 문자열도 다음 글자를 넣을 때 바로 걸린다.**

    ```py
    for _ in range(b_len):
        stack.pop()
    ```

4.  그래서 "없어질 때까지 반복"을 따로 돌 필요가 없다. 한 번만 훑으면 끝난다.

5.  마지막에 스택이 비어 있으면 `FRULA`, 아니면 쌓인 글자를 붙여 출력한다.

    ```py
    print(*stack, sep='')
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

string = stdin.readline().rstrip()
bomb = stdin.readline().rstrip()
b_len = len(bomb)
stack = []
for s in string:
    stack.append(s)
    if stack[-1] == bomb[-1]:
        if stack[-b_len:] == list(bomb):
            for _ in range(b_len):
                stack.pop()

if stack:
    print(*stack, sep='')
else:
    print("FRULA")
```

<br>

### 💾 느낀점

"지우고 다시 검사한다"를 그대로 옮기면 길이 때문에 통과할 수 없는 문제였다.
스택에 쌓으면서 끝부분만 확인하면 이어 붙인 뒤의 폭발까지 저절로 처리된다는 점이 깔끔했다.
