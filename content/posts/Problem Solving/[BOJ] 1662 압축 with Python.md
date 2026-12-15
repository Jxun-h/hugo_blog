---
author: ["Jxun-h"]
title: "[BOJ] 1662 압축 with Python"
date: "2026-12-15 21:23:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "재귀", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1662" target="_blank">BOJ 1662 압축</a>

<br>

### 💡 조건

1.  문자열에서 **K(Q)** 는 Q가 K번 반복된다는 뜻이다. K는 한 자리 숫자다.

2.  압축된 문자열이 주어질 때 **압축을 푼 문자열의 길이**를 출력한다.

3.  문자열 길이는 50 이하다.

4.  **재귀, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
33(562(71(9)))
```

#### 실행결과 1

```py
19
```

#### 예제 2

```py
123
```

#### 실행결과 2

```py
3
```

#### 예제 3

```py
10342(76)
```

#### 실행결과 3

```py
8
```

#### 예제 4

```py
0(0)
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  실제로 압축을 풀면 길이가 20억까지 커질 수 있다. **길이만** 계산해야 한다.

2.  괄호의 짝을 먼저 찾아 둔다. **스택**으로 여는 괄호 위치를 쌓고 닫을 때 짝을 기록했다.

    ```py
    if s[i] == '(':
        stack.append(i)
    elif s[i] == ')':
        key = stack.pop()
        d[key] = i
    ```

3.  그다음 구간을 **재귀로** 훑는다.
    숫자 뒤에 여는 괄호가 오면 `숫자 × (괄호 안 길이)` 를 더하고 괄호 뒤로 건너뛴다.

    ```py
    res += int(s[idx]) * solve(idx + 2, d[idx + 1])
    idx = d[idx + 1] + 1
    ```

4.  그렇지 않은 글자는 길이 1로 센다.

5.  괄호가 전혀 없으면 문자열 길이가 그대로 답이다.

6.  짝을 미리 구해 두면 재귀에서 **괄호 끝을 다시 찾지 않아도** 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = list(stdin.readline().rstrip())
stack, d = [], {}
for i in range(len(s)):
    if s[i] == '(':
        stack.append(i)

    elif s[i] == ')':
        key = stack.pop()
        d[key] = i


def solve(l, r):
    res = 0
    idx = l
    while idx < r:
        if idx + 1 == r and s[idx].isalnum():
            res += 1
            idx += 1

        elif s[idx + 1] == '(':
            res += int(s[idx]) * solve(idx + 2, d[idx + 1])
            idx = d[idx + 1] + 1

        elif s[idx + 1].isalnum() or s[idx + 1] == ')':
            res += 1
            idx += 1

    return res


print(solve(0, len(s))) if d else print(len(s))
```

<br>

### 💾 느낀점

압축을 실제로 풀면 안 되고 길이만 세야 한다는 점이 문제의 출발점이었다.
괄호 짝을 스택으로 미리 구해 두니 재귀가 구간을 건너뛰는 일만 하게 되어 깔끔했다.
