---
author: ["Jxun-h"]
title: "[BOJ] 12904 A와 B with Python"
date: "2026-12-08 19:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12904" target="_blank">BOJ 12904 A와 B</a>

<br>

### 💡 조건

1.  문자열 S와 T가 주어지고, S에 쓸 수 있는 연산은 두 가지다.
    **뒤에 A를 붙이거나**, **뒤집은 뒤 뒤에 B를 붙인다.**

2.  S를 T로 만들 수 있으면 1, 없으면 0을 출력한다.

3.  S의 길이는 1 이상 999 이하, T의 길이는 2 이상 1,000 이하이며 S가 더 짧다.

4.  **그리디 알고리즘, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
B
ABBA
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
AB
ABB
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  S에서 앞으로 밀면 매 단계마다 갈래가 두 개로 늘어나 끝이 없다.
    그런데 **T에서 거꾸로 벗기면 갈래가 하나뿐이다.** 마지막 글자가 어느 연산이었는지를 알려 주기 때문이다.

2.  마지막 글자가 `A` 면 A를 붙인 것이니 떼기만 하고,
    `B` 면 뒤집고 붙인 것이니 떼고 다시 뒤집는다.

    ```py
    if t[-1] == 'A':
        t.pop()
    else:
        t.pop()
        t.reverse()
    ```

3.  한 글자 벗길 때마다 S와 같은지 확인하고, 같아지면 `tf` 를 세워 `break` 한다.

4.  끝까지 벗겨도 만나지 못하면 0을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = list(stdin.readline().rstrip())
t = list(stdin.readline().rstrip())

tf = False

while t:
    if t[-1] == 'A':
        t.pop()
    else:
        t.pop()
        t.reverse()

    if s == t:
        tf = True
        break

print(0) if not tf else print(1)
```

<br>

### 💾 느낀점

앞으로 가면 2의 N제곱, 거꾸로 가면 한 줄기인 문제였다.
"되돌리는 방향이 결정적인가"를 먼저 보는 습관을 들여야겠다.
