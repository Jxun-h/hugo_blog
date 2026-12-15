---
author: ["Jxun-h"]
title: "[BOJ] 3986 좋은 단어 with Python"
date: "2026-12-15 22:03:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3986" target="_blank">BOJ 3986 좋은 단어</a>

<br>

### 💡 조건

1.  A와 B로만 이루어진 단어가 주어진다.

2.  같은 글자끼리 **선이 교차하지 않게** 짝지을 수 있으면 **좋은 단어**다.

3.  좋은 단어의 개수를 출력한다.

4.  **스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
ABAB
AABB
ABBA
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
3
AAA
AA
AB
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
1
ABBABB
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  교차하지 않게 짝짓는다는 것은 **괄호 짝 맞추기와 같은 구조**다.

2.  **스택**에 글자를 쌓다가, 꼭대기와 같은 글자가 나오면 짝이 맞은 것이므로 꺼낸다.

    ```py
    elif stack[-1] == i:
        stack.pop()
    ```

3.  다르면 그대로 쌓는다.

4.  단어를 다 보고 **스택이 비어 있으면** 모든 글자가 짝지어진 것이므로 좋은 단어다.

5.  글자가 두 종류뿐이라 괄호 문제와 사실상 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = 0
for _ in range(int(stdin.readline())):
    stack = []
    s = stdin.readline().rstrip()

    for i in s:
        if not stack:
            stack.append(i)

        elif stack[-1] != i:
            stack.append(i)

        elif stack[-1] == i:
            stack.pop()

    if not stack:
        ans += 1

print(ans)
```

<br>

### 💾 느낀점

"선이 교차하지 않는다"를 괄호 짝 맞추기로 바꿔 읽는 것이 이 문제의 전부였다.
스택이 비었는지로 판정하는 틀은 괄호 문제에서 그대로 가져올 수 있었다.
